<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

# console-web

<p align="center"><b>🫧 console-web — SuzumeMCP Server の管理者 WebUI / PWA（Console Profile）</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/nodes">🧩 Nodes</a>
</p>

<p align="center">
  <a href="README.md">English</a> ・ <b>日本語</b>
</p>

> 🫧 **console-web** は SuzumeMCP Server の **管理者 WebUI / PWA** です。**Console Profile**（`/console/v0`）の同一オリジン向けフロントエンドとして動き、OAuth 承認・DCR クライアントの確認・grants と guardrails・Nodes・ファイル・サーバー設定をブラウザから操作できる管理画面を提供します。

## ✨ 特徴

- 🪪 **Console Profile クライアント** — SuzumeMCP Server の `/console/v0` を同一オリジンから利用します（PWA としてインストール可能）。
- 📱 **将来のネイティブアプリと版確認** — Android / iOS などのネイティブアプリを作る予定です。接続時に Server の API 版・機能（`GET /api/v0/meta` の `api_version`・`features`）を確認します。
- 🔐 **パスワードレス認証** — WebAuthn / Passkey 優先＋TOTP フォールバック＋ECDSA P-256 端末鍵。重要操作には対象に紐づく単発消費の `reauth`（`X-Suzume-Reauth`）を使います。
- 🔁 **トークン更新のシングルフライト** — Web Locks API / `BroadcastChannel` でタブ間の Refresh Token 更新を 1 本にまとめ、同時更新による誤失効を防ぎます。
- 🍪 **堅牢な同一オリジンセッション** — `__Host-` 付き `HttpOnly; Secure; SameSite=Strict` Cookie に CSRF・`Origin` / `Sec-Fetch-Site` 検証を組み合わせ、アイドル／最大セッション寿命を管理します。
- 🧭 **OAuth 管理** — フィッシング警告付きの 8 桁コード照会と常時 2 ステップの承認／却下（`oauth.decide`）、DCR クライアントの承認一覧を扱えます。
- 🎛️ **日常運用** — 主体・grants・guardrails・Nodes・ファイル・設定をブラウザから管理できます。

## 🧩 もう 1 つのコンソール

- ⌨️ [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) — `suzumectl`。ローカル復旧・OAuth 承認・SSH 管理を担う GUI 依存ゼロの管理者 CLI。
- 🖥️ [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) — SuzumeMCP 管理コンソールのカタログ。

## 🎁 リリース

- SuzumeMCP の統合 **Stable** / **PreRelease** は [`SuzumeMCP/suzumemcp` の Releases](https://github.com/SuzumeMCP/suzumemcp/releases) から公開されます。
- コンポーネント単体のビルドは、このリポジトリの Releases から公開されます。

## 🔗 関連リポジトリ

- 🖥️ Server: [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server)
- ⌨️ CLI: [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli)
- 🎛️ コンソールカタログ: [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles)
- 🧩 Nodes: [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes)
- 🏠 統括: [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp)
---

## 🐦 SuzumeMCP について

**SuzumeMCP** は、*MCP を、どの端末からでも。* を掲げるオープンソース・セルフホストの MCP（Model Context Protocol）エコシステムです。1 つの **Server**、外向き接続だけで動く **Suzume Node Protocol**（`v0.2.0`）、管理用の **コンソール**、あらゆる端末やサービスを安全に Server へつなぐ **Nodes** で構成されます。

### 🏠 リポジトリ

| リポジトリ | 役割 |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization プロフィールと全リポジトリ共通のコミュニティファイル（Issue / PR テンプレート・セキュリティポリシー・コントリビューションガイド） |
| [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go 製エンジン、4 Profile（MCP / Console / API / Board）、`docs/` の正本仕様 |
| [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Suzume Node Protocol 公式仕様書・機械可読スキーマバンドル（`v0.2.0`） |
| [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | 公式＆コミュニティ Nodes のカタログレジストリ（`registry.json`） |
| [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | 管理コンソールのカタログ — `console-web` と `console-cli` をまとめて紹介 |
| [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | 管理者 WebUI / PWA（Console Profile） |
| [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI 依存ゼロの管理者 CLI、クロスコンパイルで全 OS 対応 |
| [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | 総合案内・リリース／配布アーキテクチャ・統合 Stable / PreRelease リリースの umbrella リポジトリ |
| [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | ランディングページ・ドキュメントサイト・自動更新 JSON（`/update/stable.json`, `/update/prerelease.json`） |
| [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | Debian / Ubuntu 向け APT リポジトリのメタデータ＆公開鍵（`/apt/`） |
| [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | Fedora / RHEL 向け DNF/RPM リポジトリのメタデータ＆公開鍵（`/rpm/`） |

### 🌐 配信・ドキュメント

- 公式サイト: <https://suzumemcp.dttjp.com> ・ Organization: <https://github.com/SuzumeMCP>
- Releases: <https://github.com/SuzumeMCP/suzumemcp/releases>
- 自動更新 JSON: `https://suzumemcp.dttjp.com/update/stable.json` / `https://suzumemcp.dttjp.com/update/prerelease.json`
- パッケージリポジトリ: `https://suzumemcp.dttjp.com/apt/`（APT）・`https://suzumemcp.dttjp.com/rpm/`（DNF/RPM）
- 共通規約: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) ・ [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🤝 コントリビューション

- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)（Apache License 2.0 ＋ DCO 署名）
- [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) ・ [セキュリティポリシー](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) ・ [行動規範](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 🐤 セルフホスト専用

SuzumeMCP は **セルフホストのソフトウェア** です。SuzumeMCP に **公式のクラウド版・ホスト版・マネージド SaaS 版はありません**。SuzumeMCP Organization は、SuzumeMCP の名前を使う第三者のホスティングサービスを運営しておらず、推奨もしていません。

- ✅ 自前のサーバーでの運用、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) と [NOTICE](NOTICE) を見てね。

## 📜 ライセンス

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors。詳しくは [LICENSE](LICENSE) と [NOTICE](NOTICE) を見てね。
