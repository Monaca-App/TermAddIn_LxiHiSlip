<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# TermAddIn_LxiHiSlip - LAN（LXI）HiSLIP / TLS 2.0 高速通信エクステンション

👉 [← TermAddIn 統合本体に戻る](https://github.com/Monaca-App/TermAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-TermAddIn%20Extension-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Released-brightgreen.svg)]()

## 📖 概要

**TermAddIn_LxiHiSlip** は、Excel 総合通信アドイン **TermAddIn** 上で動作する **LAN（LXI）計測器向け HiSLIP（High-Speed LAN Instrument Protocol / IVI-6.1）通信専用エクステンション（`TermAnalysis.LxiHiSlip`）** です。

VXI-11 の後継規格である **HiSLIP（TCP ポート `4880`・同期／非同期 2 チャネル構成）** および LXI 1.6 準拠の **HiSLIP 2.0 TLS 暗号化（`StartTLS` / `SslStream`）** を Pure C# で実装し、NI-VISA なしで最新世代の高速オシロスコープ・スペクトラムアナライザ等との大容量波形転送、非同期 SRQ・ステータス監視、および厳格な排他／共有ロック制御を実現します。

> [!NOTE]
> **利用前提およびライセンス体系**  
> 本エクステンションは [TermAddIn 本体](https://github.com/Monaca-App/TermAddIn) 上で動作する選択購入型の独立エクステンションとして提供しています。  
> ライセンスは **`TermAddIn_LxiHiSlip` 個別ライセンス（一括 ¥49,000 / 月額 ¥4,400 / 週額 ¥1,500・税別）** です（ライセンス未配置時は 10 分間の期間限定試用モードで動作します）。

---

## ✨ 主な機能・特徴

1. **IVI-6.1 準拠の同期・非同期 2 チャネル構成（TCP `4880`）を Pure C# 実装**
   * 固定 16 バイトバイナリヘッダ（`"HS"` プレフィックス）による高速プロトコル処理を外部ドライバなしで完結。Portmapper を経由しない単一既定ポート（`4880`）のため、ファイアウォール越しの計測環境にも適しています。
2. **LXI 1.6 準拠の HiSLIP 2.0 TLS 暗号化通信に対応**
   * `.NET` 標準の `System.Net.Security.SslStream` を用いた `StartTLS` 交渉をオプションサポートし、セキュリティ要件の厳しい企業ネットワーク・検査ラインでも暗号化計測通信を行えます（プロパティ画面または `LxiHiSlip_Mode` 第 3 引数で設定）。
3. **大容量波形転送 ＆ 非同期チャネルによる高応答制御**
   * `Data` / `DataEnd` メッセージと IEEE 488.2 バイナリブロック解析により高速に大容量波形データを取得可能。さらに非同期チャネル経由で **`AsyncDeviceClear` / `AsyncStatusQuery` / `AsyncLock`** をブロックなく実行でき、同期チャネルの **`Trigger`** によるプロトコルレベル計測トリガ送出にも対応しています。
4. **IPv4 / IPv6 デュアルスタック ＆ 共通基盤 `TermAnalysis.Lxi.Core` 標準同梱**
   * 共通基盤 `TermAnalysis.Lxi.Core`（無償同梱）により、IPv4 / IPv6 統一プロパティ UI（`TLS 2.0 暗号化を有効にする` チェックボックス付き）、IEEE 488.2 バイナリブロック解析、セッション管理を標準利用できます。
5. **生成 AI プロンプト ＆ `TermEmulator` 仮想スレーブ連携**
   * 計測器仕様書 PDF からのコマンド定義 CSV 自動生成 **生成 AI プロンプト（`*_prompt.md`）** に加え、 **サンプル CSV（`*.csv`）・実行ボタン付き Excel サンプルブック（`*.xlsx`・ActiveX 非依存）・TermEmulator 用プロファイル（`*.temu.xml`）の 4 点セット（全 4 機種）** を標準同梱しています。 **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** の `LxiHiSlip` 仮想スレーブ（`TermAddIn_LxiHiSlip.License` 相互共用）により、実機なしで基本 SCPI 応答を検証できます。

---

## 🖥️ GUI 画面の構成と操作方法

TermAddIn メイン画面の **[通信モード(M)]** で **LXI HiSLIP (TCP 4880 / TLS 2.0)** を選択し、 **[通信ポート(C)] ➔ [プロパティ(P)]** を開くと、本エクステンション専用の **「LXI HiSLIP」タブ** が表示されます。

![TermAddIn_LxiHiSlip 通信設定画面](./Manual/LxiHiSlip/images/term_properties_lxihislip.svg)

* **HiSLIP 接続・TLS 2.0 設定**: 計測器のホスト／IP アドレス（IPv4 / IPv6 対応）、ポート番号（既定 `4880`）、IP 優先モード、サブアドレス（既定 `hislip0`）、タイムアウト（既定 `5000` ms）、および「TLS 2.0 暗号化を有効にする」を設定します。
* **TLS 2.0 / 排他制御**: TLS 有効時は OS 標準の証明書検証（`SslPolicyErrors.None`）が適用されます。排他ロック・トリガ等は接続後に `LxiHiSlip_Lock`・`LxiHiSlip_Trigger` コマンドで制御します。
* **詳細マニュアル**: 各設定項目の詳細および TermEmulator 仮想機器連携手順は、 **[LxiHiSlip アドイン取扱説明書](./Manual/LxiHiSlip/LxiHiSlip取扱説明書.Md)** を参照してください。

---

## 🔌 提供コマンド一覧（`LxiHiSlip_*`）

| コマンド名 | 主な役割・用途 |
| :--- | :--- |
| **`LxiHiSlip_Open`** | ライセンス検証後、指定 IP・ポート（既定 `4880`）・サブアドレス（既定 `hislip0`）へ同期／非同期 2 チャネル接続 |
| **`LxiHiSlip_Close`** | 接続中の HiSLIP 同期・非同期セッションを正常切断・解放 |
| **`LxiHiSlip_Mode`** | タイムアウト・TLS 2.0 暗号化の有効／無効・送信終端設定等を動的変更 |
| **`LxiHiSlip_Send`** | `DataEnd` によるコマンド文字列の送信（変数展開対応） |
| **`LxiHiSlip_Receive`** | 送信を伴わず 1 メッセージ受信し、結果セルおよび共通受信ワークバッファへ格納 |
| **`LxiHiSlip_Query`** | コマンド送信＋応答受信を一括実行し、結果セル・共通ワークバッファ・指定変数へ格納 |
| **`LxiHiSlip_ReadBlock`** | IEEE 488.2 バイナリブロック（大容量波形・画面キャプチャ等）を高速受信・ファイル保存 |
| **`LxiHiSlip_Clear`** | 非同期チャネル経由の `AsyncDeviceClear` による入出力バッファ・状態クリア |
| **`LxiHiSlip_ReadStb`** | 非同期チャネル経由の `AsyncStatusQuery` による帯域外ステータスバイト（STB）読取 |
| **`LxiHiSlip_Trigger`** | プロトコルレベルの計測トリガ送出 |
| **`LxiHiSlip_Lock`** | 非同期チャネル経由の `AsyncLock` による排他・共有ロック取得／解放 |

---

## 📦 同梱サンプル資材（`Sample/LxiHiSlip/`）

実機なしで即座に動作確認できる **4 点セット（Shift-JIS CSV マクロ・実行ボタン付き Excel ブック（ActiveX 非依存）・TermEmulator プロファイル・AI 自動生成プロンプト）** を全 4 機種分、および生成手順をまとめた指示書を **`Sample/LxiHiSlip/`** に同梱しています（インストール時は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\TermAddIn\LXI\LxiHiSlip\` へ配置されます）。

| 対象機種 | サンプルマクロ（CSV） | Excel サンプルブック | TermEmulator プロファイル | AI 自動生成プロンプト |
| :--- | :--- | :--- | :--- | :--- |
| **Anritsu MS2850A** （シグナルアナライザ） | [`Anritsu_MS2850A.csv`](./Sample/LxiHiSlip/Anritsu_MS2850A.csv) | [`Anritsu_MS2850A.xlsx`](./Sample/LxiHiSlip/Anritsu_MS2850A.xlsx) | [`Anritsu_MS2850A.temu.xml`](./Sample/LxiHiSlip/Anritsu_MS2850A.temu.xml) | [`Anritsu_MS2850A_prompt.md`](./Sample/LxiHiSlip/Anritsu_MS2850A_prompt.md) |
| **Keysight Infiniium MXR** （オシロスコープ） | [`Keysight_MXR.csv`](./Sample/LxiHiSlip/Keysight_MXR.csv) | [`Keysight_MXR.xlsx`](./Sample/LxiHiSlip/Keysight_MXR.xlsx) | [`Keysight_MXR.temu.xml`](./Sample/LxiHiSlip/Keysight_MXR.temu.xml) | [`Keysight_MXR_prompt.md`](./Sample/LxiHiSlip/Keysight_MXR_prompt.md) |
| **R&S FSW** （シグナルアナライザ） | [`RS_FSW.csv`](./Sample/LxiHiSlip/RS_FSW.csv) | [`RS_FSW.xlsx`](./Sample/LxiHiSlip/RS_FSW.xlsx) | [`RS_FSW.temu.xml`](./Sample/LxiHiSlip/RS_FSW.temu.xml) | [`RS_FSW_prompt.md`](./Sample/LxiHiSlip/RS_FSW_prompt.md) |
| **Tektronix 5 Series MSO** （オシロスコープ） | [`Tek_MSO5.csv`](./Sample/LxiHiSlip/Tek_MSO5.csv) | [`Tek_MSO5.xlsx`](./Sample/LxiHiSlip/Tek_MSO5.xlsx) | [`Tek_MSO5.temu.xml`](./Sample/LxiHiSlip/Tek_MSO5.temu.xml) | [`Tek_MSO5_prompt.md`](./Sample/LxiHiSlip/Tek_MSO5_prompt.md) |

* **AI 自動生成共通指示書**: [`Sample/LxiHiSlip/指示書.txt`](./Sample/LxiHiSlip/指示書.txt)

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

| カテゴリ | エクステンション | 主な対象プロトコル・用途 | 価格（税別・一括） | ページ |
| :---: | :--- | :--- | :---: | :---: |
| **基本通信 ①** | **`TermAddIn_LxiRaw`** | SCPI Raw Socket (`5025`) ＋ バイナリブロック転送 | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiRaw) |
| **基本通信 ②** | **`TermAddIn_LxiVxi11`** | VXI-11 (ONC RPC / `111`) ＋ 帯域外 STB・Clear・Trigger・Lock | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiVxi11) |
| **基本通信 ③** | **`TermAddIn_LxiHiSlip`** *(本ページ)* | HiSLIP (`4880` / 2ch) ＋ LXI 1.6 TLS 2.0 高速波形転送 | ¥49,000 | 本ページ |
| **LXI 拡張 ①** | **`TermAddIn_LxiEvent`** | LXI Event Messaging (UDP `5044`) ＆ Event Logs | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiEvent) |
| **LXI 拡張 ②** | **`TermAddIn_LxiSync`** | IEEE 1588 PTPv2 時刻同期監視 ＆ Wired Trigger Bus (WTB) | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiSync) |
| **運用拡張 ③** | **`TermAddIn_LxiMulti`** | 複数 LXI 計測器の同時セッション・エイリアス管理・並列クエリ | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiMulti) |

---

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/TermAddIn_LxiHiSlip/raw/main/Setup/TermAddIn_LxiHiSlip_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`TermAddIn_LxiHiSlip_Setup.zip`](https://github.com/Monaca-App/TermAddIn_LxiHiSlip/raw/main/Setup/TermAddIn_LxiHiSlip_Setup.zip)）が直接ダウンロードされます。展開後、`TermAnalysis.LxiHiSlip\setup.exe`（または `TermAnalysis.LxiHiSlip.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[TermAddIn 本体](https://github.com/Monaca-App/TermAddIn)** （`Term.Setup` および `TermAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/TermAddIn_LxiHiSlip_Setup.zip`](https://github.com/Monaca-App/TermAddIn_LxiHiSlip/raw/main/Setup/TermAddIn_LxiHiSlip_Setup.zip)（収録内容: `TermAnalysis.LxiHiSlip/setup.exe`, `TermAnalysis.LxiHiSlip/TermAnalysis.LxiHiSlip.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Term** をすべて終了します。
2. ダウンロードした **`TermAddIn_LxiHiSlip_Setup.zip`** を展開し、 **`TermAnalysis.LxiHiSlip/`** フォルダ内の **`setup.exe`** （または **`TermAnalysis.LxiHiSlip.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は共通インストール先（`C:\Program Files (x86)\Monaca_App_Store\Monaca Common\`）へ配置され、サンプル資材が `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\TermAddIn\LXI\LxiHiSlip\` へ導入されます。
3. インストール完了後、Excel（または `Term.exe`）を起動し、メイン画面の **`[通信モード]`** メニューから **`LXI HiSLIP`** が選択できることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」（または「コントロールパネル」の「プログラムと機能」）から **`Monaca TermAnalysis.LxiHiSlip`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（TermAddIn_LxiHiSlip）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`TermAddIn`）・`Term.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥49,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxihislip) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥4,400** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxihislip) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥1,500** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxihislip) |

* ※ **ライセンスファイル名**: `TermAddIn_LxiHiSlip.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\TermAddIn_LxiHiSlip.License`（または `%USERPROFILE%\Desktop\Monaca\TermAddIn_LxiHiSlip.License`、`TermEmulator` 対応仮想スレーブと相互共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [TermAddIn 本体 README](https://github.com/Monaca-App/TermAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **親プロジェクト**: [TermAddIn](https://github.com/Monaca-App/TermAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
