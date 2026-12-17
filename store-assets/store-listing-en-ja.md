# Modbus Stability Tester — Store Listing Copy (EN / JA)

- **Target app**: `Modbus Stability Tester` (`com.oshima.modbusstabilitytester`)
- **Format**: Each copy block below (inside a `text` code fence) is plain text (no Markdown) ready to paste directly into Google Play Console.

---

## Part 1: English Store Listing (`en-US`)

### 1-1. App Title (max 30 chars)

```text
Modbus Stability Tester
```

### 1-2. Short Description (max 80 chars)

```text
Modbus TCP & RTU polling tester for PLC commissioning. Register logs & P95 RTT.
```

### 1-3. Full Description (max 4,000 chars)

```text
Continuous Modbus TCP and Modbus RTU polling tester for PLC commissioning, factory automation, HVAC/BMS, solar/BESS, and instrumentation engineers.

Single register reads do not catch intermittent bus drops. Run continuous register polling from your Android phone to measure separate Link and Data success rates, track P50/P95/P99/Max latency (RTT), classify protocol errors, and export clean field commissioning PDFs without balancing a laptop in tight panels.

FREE VS. PRO (NO ADS, NO ACCOUNT, NO SUBSCRIPTION)

FREE FEATURES
• Test connectivity free before upgrading: local LAN Modbus TCP, RTU-over-TCP for serial gateways, built-in Demo Simulator (no hardware required), and USB-OTG RS-485 (FTDI, Silicon Labs CP210x, WCH CH34x; PL2303/CDC shown as Unverified — try your own adapter free first)
• Continuous register polling stability tests up to 3 minutes or 200 requests
• Single-shot quick read (up to 5 registers, 1 saved profile), 4-endian Format Inspector, and Safe Write with hex preview & automatic Read-Back verification
• Field wiring & bus diagnostics checklist, raw TX/RX hex traffic log, Runs history, shareable 1-page watermarked PDF, diagnostic log bundle (IPs masked by default), and JSON profile import

PRO UPGRADE (ONE-TIME UNLOCK — NO SUBSCRIPTION)
• Long-duration stability tests up to 24 hours (Foreground Service with screen-off support and automatic screen-on fallback if restricted)
• Quick read and live register monitor up to 125 registers
• Clean multi-page field commissioning PDFs (A4 or US Letter, no watermark, custom company and site metadata)
• RFC 4180 CSV polling and register snapshot export, unlimited saved profiles, and JSON profile export
• Single one-time unlock with no subscription (current price is shown in the app before purchase)

KEY FEATURES

1. Connect Hub & Field Diagnostics
• Connect via LAN Modbus TCP, RTU-over-TCP, USB-OTG RS-485, or the in-memory Demo Simulator (marked DEMO in the UI and Simulated data on reports)
• Displays detected USB chip family, VID:PID, and OTG permission status alongside a commissioning checklist (A/B polarity, 120-ohm termination, common GND, baud/parity, Slave ID)

2. Registers, 4-Endian Format Inspector & Default Read-Only Safety
• Read Coils, Discrete Inputs, Input Registers, and Holding Registers (FC01–04) using 0-based, 1-based, or Modicon (40001/30001) addressing
• Format Inspector previews INT16, UINT16, INT32, UINT32, and FLOAT32 across all 4 byte orders (ABCD, CDAB, BADC, DCBA) simultaneously
• Read-Only by default: write unlock stays in memory only and auto-locks on inactivity (default 5 min), disconnect, backgrounding, or starting a stability test. Blocks broadcast ID 0, never auto-retries writes, shows the raw hex frame with hold-to-send confirmation (plus TalkBack dialog), and verifies with automatic Read-Back

3. Stability Metrics, Runs History & Raw Traffic Log
• Live tabular KPIs, RTT trend chart with error markers, max consecutive failures, disconnect count/downtime, and error breakdown: Timeout, Short Frame, CRC Mismatch, Framing, Slave/FC/TID Mismatch, Disconnect, and Modbus Exceptions (0x01–0x08, 0x0A, 0x0B)
• Inspect timestamped raw TX/RX hex frames with error-only filtering and revisit past sessions in Runs history

PRIVACY & NOTICES
• No developer servers, accounts, ads, or developer analytics SDKs. Network access is used for local LAN Modbus TCP devices and Google Play Billing (and required Play services components) for purchases and restores
• Exported PDFs are field diagnostic records only — not calibration, safety, or compliance certificates
• Modbus® is a trademark of its respective owner. This app is not affiliated with or endorsed by the Modbus Organization
```

### 1-4. Release Notes / What's New (max 500 chars)

```text
v1.0.0 — Modbus Stability Tester
• Continuous Modbus TCP, RTU-over-TCP, Demo Simulator & USB-OTG RS-485 polling stability tests for PLC commissioning
• Separate Link/Data success rates, P50/P95/P99/Max RTT, error breakdown (Exceptions 0x01–0x08, 0x0A, 0x0B) & raw TX/RX hex
• 4-endian Format Inspector (ABCD/CDAB/BADC/DCBA) & Default Read-Only safety with hold-to-send + auto Read-Back
• Free: Connectivity checks, 3-min/200-req test & 1-page PDF | Pro: One-time unlock
```

### 1-5. Play Console In-App Product (SKU) Title & Description (`en-US`)

| SKU ID | Type |
|---|---|
| `modbus_pro_unlock` | INAPP (one-time purchase, no subscription) |

```text
[modbus_pro_unlock — en-US]
Title:
Modbus Stability Tester Pro

Description:
Unlock 24h stability tests, 125-register monitor, clean PDFs, CSV & profiles.
```

---

## Part 2: Japanese Store Listing (`ja-JP`)

### 2-1. アプリ名（上限 30文字）

```text
Modbus Stability Tester
```

### 2-2. 簡単な説明（上限 80文字）

```text
PLC・計装向けModbus TCP/RTU安定性テスト。連続ポーリングのP95応答・エラー内訳・試運転PDF出力。
```

### 2-3. 詳しい説明（上限 4,000文字）

```text
PLCの試運転・工場FA・ビル空調（HVAC/BMS）・太陽光/蓄電池・計装の現場向けに設計された、Modbus TCP / Modbus RTU 連続ポーリング安定性テスト＆診断アプリです。単発のレジスタ読取では見抜けない間欠的な通信途絶やタイムアウトをAndroid端末から定量計測し、Link成功率・Data成功率、P50/P95/P99/Max応答時間（RTT）、エラー内訳、試運転用PDFレポートを現場で出力できます。

※アプリ内のUI表示は英語のみです。

【無料版で使える機能（広告なし・アカウント不要・購入前に無料試用可能）】
・全接続モードの疎通確認：ローカルLAN上のModbus TCP、ゲートウェイ向けRTU-over-TCP、実機不要の内蔵デモシミュレータ、およびUSB-OTG RS-485（FTDI / Silicon Labs CP210x / WCH CH34x対応、PL2303/CDCは未検証(Unverified)表示。お手元のアダプタで接続・無料試用いただけます）
・連続ポーリング安定性テスト（1回あたり最大3分または200リクエストまで）
・単発クイック読取（最大5レジスタ・プロファイル1件保存）、4エンディアン同時表示のFormat Inspector、生Hexプレビュー＆自動Read-Back検証付きSafe Write
・現場配線・バス診断チェックリスト、生TX/RX Hex通信ログ、過去の実行履歴（Runs）、共有可能な透かし入り1ページPDF、診断ログバンドル（IPアドレス既定マスク）、JSONプロファイル取込

【Pro版（買い切りアップグレード・サブスクリプションなし）】
・最大24時間までの長時間連続安定性テスト（Foreground Serviceによる画面消灯継続に対応。端末制約時は画面ON維持へ自動縮退）
・最大125レジスタのクイック読取およびライブモニタリング
・透かしなしの複数ページ現場診断PDF（A4 / US Letter、会社名・現場/機器メタデータ記載対応）
・RFC 4180準拠のCSVポーリング／スナップショット出力、プロファイル無制限保存、JSONプロファイル出力
・買い切り型アプリ内課金（サブスクリプションなし。価格は購入前にアプリ内で確認できます）

【主な機能】

1. 接続ハブ＆現場診断チェックリスト
・Modbus TCP / RTU-over-TCP / USB-OTG RS-485 / 内蔵デモシミュレータをワンタップで切替（内蔵デモはメモリ内のみで動作し、画面にDEMO・レポートにSimulated dataと明示）
・USBチップ種別・VID:PID・OTG権限状態の表示に加え、A/B極性・120Ω終端抵抗・共通GND・ボーレート/パリティ・スレーブIDの確認チェックリストを搭載

2. レジスタ読取・4エンディアン解析・既定Read-Only安全設計
・Coil / Discrete Input / Input Register / Holding Register（FC01〜04）を 0始まり・1始まり・Modicon表記（40001 / 30001）で読取
・Format Inspectorが INT16 / UINT16 / INT32 / UINT32 / FLOAT32 を4種類のバイト順（ABCD / CDAB / BADC / DCBA）で同時プレビュー
・既定は常にRead-Only：書込ロック解除はメモリ上のみ保持し、無操作（既定5分）・切断・バックグラウンド移行・安定性テスト開始で自動再ロック。ブロードキャストID 0を禁止し、自動リトライなし、生Hexフレーム確認＋長押し送信（TalkBackダイアログ対応）＋自動Read-Back検証で誤書込みを防止

3. 安定性メトリクス・実行履歴・生TX/RX Hexログ
・Link成功率とData成功率を分離計測し、配線・TCP疎通不良とレジスタアドレス/設定ミスを即座に切り分け
・タイムアウト、ショートフレーム、CRC不一致、フレーミング、Slave/FC/TID不一致、切断、Modbus例外コード（0x01〜0x08, 0x0A, 0x0B）を自動分類
・ミリ秒タイムスタンプ付きの生TX/RX Hexフレーム表示（エラーのみフィルタ対応）とRuns履歴での再確認・再出力

【プライバシーと権限について】
・開発者サーバーへのデータ送信、アカウント登録、広告、開発者独自の解析SDKは一切ありません
・ネットワークアクセスは、ユーザーが指定したローカルLAN上のModbus TCP機器との直接通信、およびGoogle Play課金（購入・復元と必要なPlay開発者サービス部品）にのみ使用されます
・位置情報・カメラ・マイク・連絡先・広範なストレージ権限は要求しません

【ご利用上の注意】
・アプリ内のUI表示は英語のみです
・USB-OTG RS-485変換器との組み合わせは端末・チップ・バス環境により挙動が異なる場合があります。購入前に無料版でお手元のアダプタ・機器との接続・疎通をご試用いただけます
・出力されるPDFは現場診断用の参考記録であり、校正・安全・適合を証明する公的文書ではありません
・Modbus®は各権利者の登録商標です。本アプリはModbus Organizationとは一切関係がなく、提携・承認を受けたものではありません
```

### 2-4. 最新情報 / リリースノート（上限 500文字）

```text
v1.0.0 — Modbus Stability Tester
・PLC試運転・計装現場向けのModbus TCP / RTU-over-TCP / 内蔵デモ / USB-OTG RS-485連続ポーリング安定性テストアプリを公開
・Link/Data成功率の分離計測、P50/P95/P99/Max RTT、エラー分類（例外0x01〜0x08, 0x0A, 0x0B）、生TX/RX Hex表示に対応
・4エンディアン同時表示と既定Read-Only安全設計（長押し送信＋自動Read-Back）を搭載
・無料版で疎通確認・3分/200回テスト・1ページPDFが利用可能（Pro版は買い切り・サブスクなし）
```

### 2-5. Play Console アプリ内商品（SKU）タイトル＆説明文（`ja-JP`）

| SKU ID | 種別 |
|---|---|
| `modbus_pro_unlock` | INAPP（買い切り・サブスクなし） |

```text
[modbus_pro_unlock — ja-JP]
タイトル:
Modbus Stability Tester Pro（買い切り）

説明:
最大24時間安定性テスト、125レジスタ監視、透かしなしPDF、CSV出力、無制限プロファイルを解放します。
```
