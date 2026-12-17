---
title: 'Why "Link Success" and "Data Success" Must Be Separate in Modbus Commissioning'
published: false
description: 'Single register reads hide intermittent Modbus drops. Learn why Link vs. Data rates, P95/P99 RTT, 4-endian decoding, and Read-Only guards matter on site.'
tags: modbus, android, iot, embedded
cover_image: https://raw.githubusercontent.com/kengo-oshima/modbus-stability-tester/main/store-assets/devto/devto-cover-en.png
---

## The Single-Read Illusion

If you have ever commissioned a Modbus TCP gateway, a VFD, a power meter, or a BMS controller, you know how easy it is to declare victory too early. You fire off a single `FC03` read, get back two plausible 16-bit words, close your tool, and move on to the next panel.

The trouble is that a single successful poll only proves that *one* transaction happened to slip through under quiet conditions. It tells you almost nothing about whether the bus will stay healthy once adjacent drives spin up, a serial-to-Ethernet gateway queues concurrent TCP clients, or a marginally terminated RS-485 line picks up electrical noise. Worse, when a poll *does* fail, a flat "success vs. failure" counter lumps physical wiring faults and register-map typos into the same bucket.

When I started designing an Android-based Modbus stability diagnostic tool, I realized most commissioning frustrations come down to four concrete engineering problems:

1. **Conflating transport health with register-map correctness.**
2. **Trusting averages instead of tail latency, failure streaks, and explicit error classes.**
3. **Guessing 32-bit word/byte orders and 0-based vs. Modicon addresses by trial and error.**
4. **Keeping write capability unlocked on a live panel where one stray tap can change a setpoint.**

Below are the protocol patterns and design trade-offs behind solving each of those four problems.

---

## 1. Splitting "Link Success" from "Data Success"

In Modbus, an exception response is **not** a broken link.

Suppose you send an `FC03` (Read Holding Registers) request to Slave ID `1`, and the device answers cleanly with function code `0x83` and exception code `0x02` (`Illegal Data Address`) — with a valid CRC-16 on RTU or matching Transaction ID and length header on TCP.

Think about what that frame just proved:

- Your IP/port or serial baud/parity/stop-bits are right.
- Polarity, termination, and Slave ID are right.
- The device received your request, parsed it, and transmitted a well-formed Modbus reply back.

If your diagnostic tool simply marks that poll as "Failed," your overall success rate drops to `0%`, and you can easily waste twenty minutes checking cables, gateways, or firewall rules when the wire is actually fine and you are simply off by one on the register offset.

Splitting poll outcomes into two independent percentages fixes this immediately:

| Metric | What counts as a pass | What a drop tells you |
|---|---|---|
| **Link Success** | Any valid Modbus reply — normal responses *and* valid Modbus exception frames | Physical layer, wiring, termination, gateway queue, TCP socket, baud/parity, or Slave ID is unhealthy |
| **Data Success** | Normal, non-exception replies only | Register map, function code, address offset, or slave internal state (`Device Busy`, `Device Failure`) needs attention |

Seeing **Link Success: 100.00% / Data Success: 0.00%** immediately points you to the register map or addressing convention. Seeing **Link Success: 91.50% / Data Success: 91.50%** points you straight at the transport, noise floor, or timeout budget.

### Link vs. Data Classification, in Code

Modeling each poll outcome as a three-way sealed type makes that separation impossible to accidentally blur:

```kotlin
// Modbus has three distinct outcomes for a single request:
//  - Success:   a normal reply came back.
//  - Exception: the device explicitly refused the request (e.g. "Illegal Data Address") —
//               the LINK is fine, only the DATA request was rejected.
//  - Failure:   no valid Modbus frame came back at all (timeout, CRC mismatch, disconnect...).
sealed interface ModbusResult {
    class Success(/* ... */) : ModbusResult
    class Exception(val code: Int /* ... */) : ModbusResult
    class Failure(val kind: ErrorKind /* ... */) : ModbusResult
}

class StabilityCounters {
    private var requests = 0L
    private var linkOk = 0L   // valid frames: Success + Exception
    private var dataOk = 0L   // normal replies only: Success

    fun record(result: ModbusResult) {
        requests++
        when (result) {
            is ModbusResult.Success -> { linkOk++; dataOk++ }
            is ModbusResult.Exception -> linkOk++          // link worked, data request was refused
            is ModbusResult.Failure -> { /* neither counter increments */ }
        }
    }

    val linkSuccessPct: Double? get() = if (requests == 0L) null else linkOk * 100.0 / requests
    val dataSuccessPct: Double? get() = if (requests == 0L) null else dataOk * 100.0 / requests
}
```

### Why Averages Hide Field Problems

Once you poll continuously instead of once, mean round-trip time (RTT) is almost as misleading as a single read. A bus that answers in 12 ms for 98 polls and stalls for 280 ms on two polls still looks calm in an average — right up until a tight SCADA scan cycle starts timing out.

For continuous commissioning runs, four stats give a much sharper picture than an average alone:

- **P50 / P95 / P99 / Max RTT**: Separates normal baseline latency (P50) from tail spikes (P95/P99) and worst-case stalls (Max) caused by gateway contention or bus turnaround delays. By design, P99 is reported as `n/a` (`n/a (n<100)`) until at least 100 samples have accumulated — below that threshold a 99th-percentile estimate is statistically meaningless, so the tool says so explicitly instead of guessing.
- **Max Consecutive Failures**: Five isolated single-poll timeouts over an hour behave very differently from five timeouts *in a row* (which trips most PLC watchdog timers). Crucially, a valid Modbus exception reply resets this streak just like a normal reply does — the link is still alive, so protocol rejections never inflate a count of real transport failures.
- **Disconnect Count & Downtime**: Crucial on Modbus TCP / RTU-over-TCP links where a gateway silently drops idle or contested sockets.
- **Explicit Error Taxonomy**: Every non-normal outcome should land in a specific diagnostic bucket rather than a generic "error":
  - Transport & framing: `Timeout`, `Short Frame`, `CRC Mismatch`, `Framing`, `Slave/FC/TID Mismatch`, `Disconnect`, `IO Error`.
  - Protocol exceptions: Standard Modbus exception codes `0x01` (Illegal Function), `0x02` (Illegal Data Address), `0x03` (Illegal Data Value), `0x04` (Device Failure), `0x05` (Acknowledge), `0x06` (Device Busy), `0x07` (Negative Acknowledge), `0x08` (Memory Parity Error), `0x0A` (Gateway Path Unavailable), and `0x0B` (Gateway Target Failed to Respond).

### Constant-Memory Percentiles (and Why P99 Waits for 100 Samples)

To keep memory flat during multi-hour stability tests without sorting an ever-growing sample array, RTTs can be recorded into a fixed-bin histogram (`0–100 ms` at `0.1 ms` resolution, `100 ms–1 s` at `1 ms`, `1–10 s` at `10 ms`, plus one overflow bin — 2,801 counters total):

```kotlin
class LatencyHistogram {
    private val counts = LongArray(BIN_COUNT)
    var count: Long = 0; private set
    var maxUs: Long = 0; private set

    fun record(us: Long) {
        counts[binOf(us)]++
        count++
        if (us > maxUs) maxUs = us
    }

    /** Returns null when fewer than [minSamples] samples exist (e.g. P99 uses minSamples = 100). */
    fun percentileUs(p: Double, minSamples: Int = 1): Long? {
        if (count < minSamples || count == 0L) return null
        val rank = Math.ceil(p / 100.0 * count).toLong().coerceIn(1, count)
        var cumulative = 0L
        for (bin in counts.indices) {
            cumulative += counts[bin]
            if (cumulative >= rank) return minOf(upperEdgeUs(bin), maxUs)
        }
        return maxUs
    }

    companion object {
        private const val B1 = 1000      // 0..100 ms, 0.1 ms bins
        private const val B2 = B1 + 900  // 100 ms..1 s, 1 ms bins
        private const val B3 = B2 + 900  // 1..10 s, 10 ms bins
        const val BIN_COUNT = B3 + 1

        fun binOf(us: Long): Int = when {
            us < 100_000 -> (us / 100).toInt()
            us < 1_000_000 -> B1 + ((us - 100_000) / 1_000).toInt()
            us < 10_000_000 -> B2 + ((us - 1_000_000) / 10_000).toInt()
            else -> BIN_COUNT - 1
        }

        fun upperEdgeUs(bin: Int): Long = when {
            bin < B1 -> (bin + 1) * 100L
            bin < B2 -> 100_000L + (bin - B1 + 1) * 1_000L
            bin < B3 -> 1_000_000L + (bin - B2 + 1) * 10_000L
            else -> Long.MAX_VALUE
        }
    }
}
```

![Live Modbus stability test screen showing separate Link Success and Data Success KPIs, P50/P95/P99/Max RTT, consecutive failures, and an RTT trend chart running against the built-in Demo Simulator](https://raw.githubusercontent.com/kengo-oshima/modbus-stability-tester/main/store-assets/devto/modbus-01-test-live-dark.png)
*Figure 1: Separate Link Success ("valid replies") and Data Success ("normal replies") KPIs alongside P50/P95/P99/Max RTT (note `P99 ms: n/a` at 27 requests) and max consecutive failures. Notice the explicit `DEMO` and `Simulated` badges when running against the built-in simulator.*

---

## 2. Eliminating 32-Bit Byte-Order & Addressing Guesswork

Classic Modbus defines 16-bit registers (`uint16` / `int16`) transmitted big-endian per register, and stops there. It never standardized how a 32-bit value — an `INT32`, `UINT32`, or IEEE-754 `FLOAT32` — should be split across two consecutive 16-bit registers.

As a result, every vendor picks one of four byte orders:

- **`ABCD` (Big-Endian)**: High word first, high byte first.
- **`CDAB` (Word-Swapped / Little-Endian Word)**: Low word first, big-endian bytes inside each 16-bit register (very common on Modicon-heritage PLCs and many energy meters).
- **`BADC` (Byte-Swapped)**: High word first, bytes swapped inside each register.
- **`DCBA` (Little-Endian)**: Low word first, low byte first.

On top of that, vendor manuals mix three addressing conventions for the exact same wire offset:

| Wire Offset (0-based) | 1-based Offset | Modicon Notation (Holding / Input) |
|---:|---:|---|
| `0` | `1` | `40001` / `30001` |
| `4` | `5` | `40005` / `30005` |
| `20` | `21` | `40021` / `30021` |

When a manual says "Register 40005, Float32" and omits the word order, engineers routinely burn ten minutes toggling settings one by one — and if they are also off by one register (`40004` vs `40005`), the float looks like garbage in *every* byte order.

### A Concrete IEEE-754 Example

Take two consecutive Holding Registers read from wire addresses `4` and `5`:

- Register `4`: `0x436A` (`UINT16 = 17258`, `INT16 = 17258`)
- Register `5`: `0xCDEC` (`UINT16 = 52716`, `INT16 = -12820`)

Label those four bytes `A = 0x43`, `B = 0x6A`, `C = 0xCD`, `D = 0xEC`. Reassembling the exact same two registers in all four 32-bit orders produces wildly different values:

| Byte Order | Reassembled 32-Bit Hex | IEEE-754 `FLOAT32` | `INT32` | `UINT32` |
|---|---|---|---|---|
| **`ABCD`** | `0x436ACDEC` | **`234.8044`** (e.g., 234.8 V) | `1131073004` | `1131073004` |
| **`CDAB`** | `0xCDEC436A` | `-4.955e+08` | `-840154262` | `3454813034` |
| **`BADC`** | `0x6A43ECCD` | `5.921e+25` | `1782836429` | `1782836429` |
| **`DCBA`** | `0xECCD6A43` | `-1.987e+27` | `-322082237` | `3972885059` |

When you display all four interpretations simultaneously right under the raw hex registers, the right byte order jumps off the screen in one second: `234.8` is obviously a real line voltage, while `-4.955e+08`, `5.921e+25`, and `-1.987e+27` are unmistakable byte-order mismatches. And if *none* of the four orders look plausible, you immediately suspect an off-by-one address shift rather than wasting time cycling through endian menus.

### Decoding All Four Byte Orders in Code

The core 32-bit reassembly takes only a few lines of Kotlin — swap bytes inside each 16-bit word for `BADC`/`DCBA`, swap word order for `CDAB`/`DCBA`, and reinterpret the 32 bits as IEEE-754 `Float`:

```kotlin
enum class ByteOrder { ABCD, CDAB, BADC, DCBA }

/**
 * Combines two 16-bit register words into a 32-bit value according to the wire byte order.
 * Example for 1.0f (0x3F800000): ABCD=[0x3F80,0x0000] CDAB=[0x0000,0x3F80]
 *                                 BADC=[0x803F,0x0000] DCBA=[0x0000,0x803F]
 */
object WordCodec {
    private fun swap16(v: Int) = ((v and 0xFF) shl 8) or ((v ushr 8) and 0xFF)

    fun combine32(w0: Int, w1: Int, order: ByteOrder): Long {
        val (hi, lo) = when (order) {
            ByteOrder.ABCD -> w0 to w1
            ByteOrder.CDAB -> w1 to w0
            ByteOrder.BADC -> swap16(w0) to swap16(w1)
            ByteOrder.DCBA -> swap16(w1) to swap16(w0)
        }
        return ((hi.toLong() and 0xFFFF) shl 16) or (lo.toLong() and 0xFFFF)
    }

    fun decodeFloat32(w0: Int, w1: Int, order: ByteOrder): Float =
        Float.fromBits(combine32(w0, w1, order).toInt())
}

// From the example table above:
// decodeFloat32(0x436A, 0xCDEC, ByteOrder.ABCD) -> 234.80438f (rounds to 234.8044)
```

![Format Inspector showing raw Holding Registers 4 (436A) and 5 (CDEC) decoded simultaneously as FLOAT32, INT32, and UINT32 across ABCD, CDAB, BADC, and DCBA](https://raw.githubusercontent.com/kengo-oshima/modbus-stability-tester/main/store-assets/devto/modbus-03-format-inspector-dark.png)
*Figure 2: Reading two Holding Registers once and decoding `ABCD`, `CDAB`, `BADC`, and `DCBA` side by side removes trial-and-error from byte-order identification.*

---

## 3. Designing a Default Read-Only Guard for Live Panels

A phone or tablet sitting in front of a live control cabinet is a very different ergonomic environment from a desktop IDE. Gloves, glare, cramped enclosures, and hurried taps make accidental writes a real risk — especially if a tool remembers "Write Mode: ON" from a bench session last week.

A defensive write architecture for a field commissioning utility should treat writing as an ephemeral, opt-in privilege rather than a persistent preference:

1. **Read-Only by default, never persisted.** On launch and on every new connection, the tool starts in `READ-ONLY SAFE` mode. Unlocking writes lives in RAM only — never saved to `SharedPreferences`, DataStore, or a profile file.
2. **Aggressive automatic re-lock triggers.** Even after an explicit unlock, the guard drops back to Read-Only automatically on:
   - Inactivity timeout (default 5 minutes)
   - Link disconnect
   - App moving to the background
   - Starting a continuous stability test (so a long polling run can never coexist with an armed write state)
3. **Protocol-level hard blocks.** Reject Broadcast Slave ID `0` unconditionally so a typo cannot broadcast a write across every slave on a serial multidrop bus.
4. **Never auto-retry writes.** Read polls can safely retry or continue after a timeout; write commands cannot. If a write times out, you do not know whether the slave executed the write and its reply was lost on the wire. Sending it once and letting the operator inspect the result prevents duplicate state transitions.
5. **Show the exact raw wire frame + require deliberate confirmation.** Before anything hits the socket or serial port, render the exact hex bytes that will be transmitted. For example, writing `42` (`0x002A`) to Holding Register `20` (`0x0014`, Modicon `40021`) on Slave `1` via `FC06` displays:

```text
01 06 00 14 00 2A 48 11
│  │  └──┬┘ └──┬┘ └──┬┘
│  │     │     │     └─ CRC-16/Modbus (0x1148, transmitted LSB-first)
│  │     │     └─────── Value: 42 (0x002A)
│  │     └───────────── Register address: 20 (0x0014, 0-based)
│  └─────────────────── Function code: 06 (Write Single Register)
└────────────────────── Slave ID: 1
```

Pair that preview with a **hold-to-send** gesture (with a confirmation dialog path for TalkBack accessibility users) so an accidental brush on the screen cannot fire the frame.
6. **Automatic Read-Back verification.** Immediately after the single write completes, issue a read of the same address and compare the returned value against what you sent. Some devices silently clamp out-of-range setpoints or ignore writes when in Remote/Local lockout — Read-Back surfaces that immediately.
7. **Scope restraint.** Field writes stay confined to the smallest frame that can carry a single target value: single-coil (`FC05`) or single-register (`FC06`) for 16-bit values, and multiple-register (`FC16`, `WriteMultipleRegisters`) only when a 32-bit type (`INT32`/`UINT32`/`FLOAT32`) needs two consecutive registers for one logical write. Multiple-coil writes (`FC15`, `WriteMultipleCoils`) are implemented at the protocol layer but are never reachable from the write UI — every user-initiated write still targets exactly one register definition, stays atomic, is easy to inspect as a short raw frame, and is verified with a single Read-Back.

### Enforcing the Guard in Memory

Keeping the write lock state machine in memory — with explicit hooks for every automatic re-lock trigger and a hard reject on Slave ID `0` — ensures UI screens cannot accidentally bypass the safety model:

```kotlin
enum class WriteState { LOCKED, UNLOCKED, PREVIEW /* ...SENDING, VERIFYING, RESULT_* */ }

/**
 * Read-only safety lock. Lives in memory only — never persisted — so every process start,
 * reconnect, or return from background begins LOCKED. Broadcast writes (slave id 0) are
 * always refused, and nothing is ever retried automatically.
 */
class WriteGuard(
    private val idleLockMs: Long = 5 * 60_000L // Inactivity timeout (default 5 minutes)
) {
    var state: WriteState = WriteState.LOCKED
        private set
    private var expiresAtMs: Long = 0

    fun unlock(profileAllowsWrite: Boolean, nowMs: Long): Boolean {
        if (!profileAllowsWrite) return false
        state = WriteState.UNLOCKED
        expiresAtMs = nowMs + idleLockMs
        return true
    }

    /** Call on every user interaction; an expired session locks instead of extending. */
    fun touch(nowMs: Long) {
        if (state != WriteState.LOCKED && nowMs >= expiresAtMs) lock()
        else if (state == WriteState.UNLOCKED) expiresAtMs = nowMs + idleLockMs
    }

    fun lock() { state = WriteState.LOCKED }

    // Automatic re-lock triggers, regardless of the inactivity timeout:
    fun onDisconnected() = lock()      // Link disconnect
    fun onAppBackgrounded() = lock()   // App moving to the background
    fun onTestStarted() = lock()       // Starting a continuous stability test

    fun beginPreview(slaveId: Int, profileAllowsWrite: Boolean, registerWritable: Boolean): Boolean {
        if (state != WriteState.UNLOCKED) return false
        if (!profileAllowsWrite || !registerWritable) return false
        if (slaveId == 0) return false          // broadcast writes are always forbidden
        state = WriteState.PREVIEW
        return true
    }
}
```

![Safe Write confirmation sheet showing the target register, warning banner, exact raw hex frame 01 06 00 14 00 2A 48 11, single-shot read-back note, and Hold to send button](https://raw.githubusercontent.com/kengo-oshima/modbus-stability-tester/main/store-assets/devto/modbus-04-safe-write-light.png)
*Figure 3: Explicit write confirmation displaying the exact RTU wire frame (`01 06 00 14 00 2A 48 11`), single-shot no-retry policy, automatic Read-Back notice, and hold-to-send control.*

---

## 4. Testing Safely Without Risking a Live Bus (and Honest Notes on USB-RS485)

Before plugging any new diagnostic tool into production hardware, you want a safe way to verify its behavior, timeout handling, and report format.

In practice, three transport paths cover most commissioning and pre-deployment workflows:

- **Modbus TCP**: Direct LAN connection to PLCs, smart meters, or Modbus TCP servers on port `502` (or a custom port).
- **RTU-over-TCP**: Raw Modbus RTU frames (with CRC-16) tunneled over a TCP socket — standard for Ethernet-to-RS485 serial gateways.
- **In-Memory Byte-Level Demo Simulator**: Generates realistic live register values and periodic injected faults completely in memory without opening any network port or touching any wire. One non-negotiable UI rule here: **never disguise simulated runs as real measurements.** Keep a permanent `DEMO` badge in the live view and stamp every simulated run and exported report clearly as `Simulated`.

### An Honest Note on USB-OTG RS-485

Android devices with USB Host (OTG) support can talk to USB-to-RS485 serial adapters via `usb-serial-for-android`, and the app implements USB-OTG RS-485 targeting **FTDI**, **Silicon Labs CP210x**, and **WCH CH34x** chipsets (with **PL2303** and generic **CDC** devices explicitly flagged as `Unverified` in the UI, alongside detected VID:PID and OTG permission status).

However, I want to be completely transparent about the current validation status: **Modbus TCP, RTU-over-TCP, and the built-in Demo Simulator are where testing has focused so far.** USB-OTG RS-485 is implemented in the app and completely free to test with your own adapter before buying anything, **but extended real-hardware validation across physical USB-RS485 adapters has not been completed yet.** Because RS-485 timing, driver latency, and turnaround behavior vary noticeably across phone models and USB-serial bridges, I do not claim hardware compatibility guarantees — and if you test it on a real bus with an FTDI, CP210x, or CH34x converter, candid feedback on how timing and framing hold up is genuinely helpful.

---

## 5. The Tool I Built (Transparent Free vs. Pro Breakdown)

Full disclosure: I'm an independent developer (BigIsland), and the design patterns above are implemented in an Android app I built called **Modbus Stability Tester** (Android only — there is no iOS version).

It is a focused field stability diagnostic tool, not a SCADA client. There are no ads, no user accounts, no developer analytics SDKs, and no subscription. Network access is used strictly for local LAN Modbus TCP / RTU-over-TCP targets you enter and Google Play Billing for Pro unlocks and restores.

Here is the exact breakdown of what is free vs. paid:

- **Free (try every connection path before spending anything):**
  - Full connectivity checks across Modbus TCP, RTU-over-TCP, the built-in Demo Simulator, and USB-OTG RS-485 (so you can test your own adapter free first)
  - Field wiring & bus diagnostics checklist (A/B polarity, 120-ohm termination, common GND, baud/parity, Slave ID)
  - Continuous stability tests up to **3 minutes or 200 requests**
  - Single-shot quick read up to **5 registers** (`FC01–04`, 0-based / 1-based / Modicon addressing), 4-endian Format Inspector, and Safe Write (`FC05`/`FC06`, plus `FC16` for 32-bit register values) with hex preview & automatic Read-Back
  - Raw TX/RX hex traffic log (with errors-only filter), Runs history, **1 saved profile** + JSON profile import, diagnostic log bundle (IPs masked by default), and a shareable **1-page watermarked (`FREE VERSION`) PDF**
- **Pro (US $19.99 one-time unlock — no subscription; Google Play converts this to your local currency automatically):**
  - Long-duration stability tests up to **24 hours** (Foreground Service with screen-off support and automatic screen-on fallback if restricted by the device)
  - Quick read and live register monitor up to **125 registers**
  - Clean multi-page A4 / US Letter field diagnostic PDFs (no watermark, custom company/site metadata, latency bucket table, and error log)
  - RFC 4180 CSV export (summary, samples, and buckets), unlimited saved profiles, and JSON profile export

**Google Play (Android only):** https://play.google.com/store/apps/details?id=com.oshima.modbusstabilitytester

*Note on reports & trademarks: Exported PDFs are field diagnostic records only — not calibration, safety, or compliance certificates. Modbus® is a trademark of its respective owner. This is an independent tool and is not affiliated with or endorsed by the Modbus Organization.*

---

## Questions for Engineers Commissioning Modbus Networks

If you regularly troubleshoot Modbus TCP or RTU networks on site, I would genuinely appreciate your technical perspective in the comments:

1. **Missing metrics or data types:** Beyond P50/P95/P99/Max RTT, consecutive failures, and 16/32-bit integers and floats, what counters or register formats (for example, `INT64`, `FLOAT64`, or packed ASCII strings) do you run into most often during commissioning?
2. **Real-world transport behavior:** If you try polling a real PLC, meter, or serial-to-Ethernet gateway over TCP/RTU-over-TCP — or test an FTDI, CP210x, or CH34x USB-RS485 adapter on your bus — how do turnaround timing, framing stability, and timeout thresholds behave in your environment?
