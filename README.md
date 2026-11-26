<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# TermAddIn_LxiHiSlip - LAN（LXI）HiSLIP / TLS 2.0 高速通信エクステンション

👉 [← TermAddIn 統合本体に戻る](https://github.com/Monaca-App/TermAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-TermAddIn%20Extension-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Planning%20(Phase%203)-yellow.svg)]()

## 📖 概要

**TermAddIn_LxiHiSlip** は、Excel 総合通信アドイン **TermAddIn** 上で動作する **LAN（LXI）計測器向け HiSLIP（High-Speed LAN Instrument Protocol / IVI-6.1）通信専用エクステンション（`TermAnalysis.LxiHiSlip`）** です。

VXI-11 の後継規格である **HiSLIP（TCP ポート `4880`・同期／非同期 2 チャネル構成）** および LXI 1.6 準拠の **HiSLIP 2.0 TLS 暗号化（`StartTLS` / `SslStream`）** を Pure C# で実装し、NI-VISA なしで最新世代の高速オシロスコープ・スペクトラムアナライザ等との大容量波形転送、非同期 SRQ・ステータス監視、および厳格な排他／共有ロック制御を実現します。

> [!NOTE]
> **提供ステータスおよび利用前提（企画中・Phase 3 リリース予定）**  
> 本エクステンションは現在 **企画・設計段階（Phase 3 実装予定）** であり、[TermAddIn 本体](https://github.com/Monaca-App/TermAddIn) 上で動作する選択購入型の独立エクステンションとして提供予定です。  
> 予定価格は **`TermAddIn_LxiHiSlip` 個別ライセンス（一括 ¥49,000 / 月額 ¥4,400 / 週額 ¥1,500・税別・予定）** を想定しています（ライセンス未配置時は 10 分間の期間限定試用モードで動作予定）。

---

## ✨ 主な機能・特徴

1. **IVI-6.1 準拠の同期・非同期 2 チャネル構成（TCP `4880`）を Pure C# 実装**
   * 固定 16 バイトバイナリヘッダ（`"HS"` プレフィックス）による高速プロトコル処理を外部ドライバなしで完結。Portmapper を経由しない単一既定ポート（`4880`）のため、ファイアウォール越しの計測環境にも適しています。
2. **LXI 1.6 準拠の HiSLIP 2.0 TLS 暗号化通信に対応**
   * `.NET` 標準の `System.Net.Security.SslStream` を用いた `StartTLS` 交渉をオプションサポートし、セキュリティ要件の厳しい企業ネットワーク・検査ラインでも暗号化計測通信を行えます。
3. **大容量波形転送 ＆ 非同期チャネルによる高応答制御**
   * `Data` / `DataEnd` メッセージと IEEE 488.2 バイナリブロック解析により高速に大容量波形データを取得可能。さらに非同期チャネル経由で **`AsyncDeviceClear` / `AsyncStatusQuery` / `AsyncLock` / `Trigger`** をブロックなく実行できます。
4. **mDNS 自動発見・LXI XML 識別（HTTP / HTTPS）・Web UI 起動を標準同梱**
   * 共通基盤 `TermAnalysis.Lxi.Core`（無償同梱）により、`_hislip._tcp.local` の自動検出、HTTPS 対応 LXI XML 識別、および機器 Web UI 起動を標準利用できます。
5. **生成 AI プロンプト ＆ `TermEmulator` 仮想 HiSLIP スレーブ連携**
   * 計測器仕様書 PDF からのコマンド定義 CSV 自動生成 AI プロンプトを標準同梱予定です。また **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** の `LxiHiSlip` 仮想スレーブ（同期／非同期 2 接続・TLS 模擬対応、`TermAddIn_LxiHiSlip.License` 相互共用）により、実機なしで検証できます。

---

## 🔌 提供予定コマンド一覧（`LxiHiSlip_*`）

| コマンド名 | 主な役割・用途 |
| :--- | :--- |
| **`LxiHiSlip_Open`** | ライセンス検証後、指定 IP・ポート（既定 `4880`）・サブアドレス（既定 `hislip0`）へ同期／非同期 2 チャネル接続 |
| **`LxiHiSlip_Close`** | 接続中の HiSLIP 同期・非同期セッションを正常切断・解放 |
| **`LxiHiSlip_Mode`** | タイムアウト・TLS 2.0 暗号化の有効／無効・送信終端設定等を動的変更 |
| **`LxiHiSlip_Send`** | `DataEnd` によるコマンド文字列の非同期送信（変数展開対応） |
| **`LxiHiSlip_Receive`** | 送信を伴わず 1 メッセージ受信し、結果セルおよび共通受信ワークバッファへ格納 |
| **`LxiHiSlip_Query`** | コマンド送信＋応答受信を一括実行し、結果セル・共通ワークバッファ・指定変数へ格納 |
| **`LxiHiSlip_ReadBlock`** | IEEE 488.2 バイナリブロック（大容量波形・画面キャプチャ等）を高速受信・ファイル保存 |
| **`LxiHiSlip_Clear`** | 非同期チャネル経由の `AsyncDeviceClear` による入出力バッファ・状態クリア |
| **`LxiHiSlip_ReadStb`** | 非同期チャネル経由の `AsyncStatusQuery` による帯域外ステータスバイト（STB）読取 |
| **`LxiHiSlip_Trigger`** | プロトコルレベルの計測トリガ送出 |
| **`LxiHiSlip_Lock`** | 非同期チャネル経由の `AsyncLock` による排他・共有ロック取得／解放 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須アドイン** | [TermAddIn](https://github.com/Monaca-App/TermAddIn) (Excel VSTO アドイン) |
| **ランタイム** | .NET Framework 4.8 / Visual Studio 2010 Tools for Office Runtime（※ NI-VISA / Bonjour 不要） |
| **インターフェース** | Ethernet (TCP/IP / IPv4・IPv6 デュアルスタック対応、Auto-IP 直結対応) |
| **対応プロトコル** | HiSLIP 1.1 / 2.0 (IVI-6.1 / TCP `4880` / TLS 暗号化対応)、mDNS (UDP `5353`)、LXI XML Identification |

---

## 🔗 LAN（LXI 規格）独立エクステンション・ラインナップ

| カテゴリ | エクステンション | 主な対象プロトコル・用途 | 予定価格（税別・一括） | ページ |
| :---: | :--- | :--- | :---: | :---: |
| **基本通信 ①** | **`TermAddIn_LxiRaw`** | SCPI Raw Socket (`5025`) ＋ バイナリブロック転送 | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiRaw) |
| **基本通信 ②** | **`TermAddIn_LxiVxi11`** | VXI-11 (ONC RPC / `111`) ＋ 帯域外 STB・Clear・Trigger・Lock | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiVxi11) |
| **基本通信 ③** | **`TermAddIn_LxiHiSlip`** *(本ページ)* | HiSLIP (`4880` / 2ch) ＋ LXI 1.6 TLS 2.0 高速波形転送 | ¥49,000 | 本ページ |
| **LXI 拡張 ①** | **`TermAddIn_LxiEvent`** | LXI Event Messaging (UDP `5044` / TCP) ＆ Event Logs | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiEvent) |
| **LXI 拡張 ②** | **`TermAddIn_LxiSync`** | IEEE 1588 PTPv2 時刻同期監視 ＆ Wired Trigger Bus (WTB) | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiSync) |
| **運用拡張 ③** | **`TermAddIn_LxiMulti`** | 複数 LXI 計測器の同時セッション・エイリアス管理・並列クエリ | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiMulti) |

---

## 💳 ライセンス・予定価格プラン（TermAddIn_LxiHiSlip）

> [!NOTE]
> **リリース準備中（予定価格）**  
> 本エクステンションは Phase 3 として開発予定です。以下は設計検討段階の予定価格（税別）であり、正式リリース時にインストーラーおよびオンライン決済リンクを公開します。

| プラン | 予定価格（税別） | ステータス |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥49,000** | 準備中（Phase 3 予定） |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。 | **¥4,400** / 月 | 準備中（Phase 3 予定） |
| **週額サブスクリプション**<br>短期評価や単発テスト向けのプランです。 | **¥1,500** / 週 | 準備中（Phase 3 予定） |

* ※ **ライセンスファイル名（予定）**: `TermAddIn_LxiHiSlip.License`
* ※ **配置先**: `%USERPROFILE%\Desktop\Monaca\TermAddIn_LxiHiSlip.License`（`TermEmulator` 対応仮想スレーブと相互共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **親プロジェクト**: [TermAddIn](https://github.com/Monaca-App/TermAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
