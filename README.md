<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

# console-web

<p align="center"><b>🫧 console-web — Administrator WebUI / PWA for SuzumeMCP Server (Console Profile)</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 Official site</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/nodes">🧩 Nodes</a>
</p>

<p align="center">
  <b>English</b> ・ <a href="README.ja.md">日本語</a>
</p>

> 🫧 **console-web** is the **administrator WebUI / PWA** for SuzumeMCP Server. It runs as a same-origin front end for the **Console Profile** (`/console/v0`) and gives administrators a browser workspace for OAuth approval, DCR client review, grants and guardrails, Nodes, files, and server settings.

## ✨ Features

- 🪪 **Console Profile client** — talks to `/console/v0` of SuzumeMCP Server from the same origin (installable as a PWA).
- 📱 **Future native apps & version check** — native apps for Android / iOS are planned; the client checks the Server's API version and features (`GET /api/v0/meta`: `api_version`, `features`) on connect.
- 🔐 **Passwordless sign-in** — WebAuthn / Passkey first with TOTP fallback and ECDSA P-256 device keys; sensitive actions go through single-use `reauth` (`X-Suzume-Reauth`) bound to the target.
- 🔁 **Single-flight token refresh** — Web Locks API / `BroadcastChannel` keep refresh-token rotation to one request across tabs, preventing false family revocation on parallel refreshes.
- 🍪 **Hardened same-origin session** — `__Host-` prefixed `HttpOnly; Secure; SameSite=Strict` cookie with CSRF and `Origin` / `Sec-Fetch-Site` checks, plus idle/max session lifetimes.
- 🧭 **OAuth administration** — 8-digit code lookup with phishing warnings and always two-step approve / deny (`oauth.decide`), and DCR client approval lists.
- 🎛️ **Day-to-day operations** — manage principals, grants, guardrails, Nodes, files, and settings from the browser.

## 🧩 Companion consoles

- ⌨️ [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) — `suzumectl`, the GUI-free administrator CLI for local recovery, OAuth approval, and SSH administration.
- 🖥️ [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) — the catalog of SuzumeMCP administrative consoles.

## 🎁 Releases

- Integrated **Stable** and **PreRelease** builds of SuzumeMCP are published from [`SuzumeMCP/suzumemcp` Releases](https://github.com/SuzumeMCP/suzumemcp/releases).
- Individual component builds are published as Releases of this repository.

## 🔗 Related repositories

- 🖥️ Server: [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server)
- ⌨️ CLI: [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli)
- 🎛️ Consoles catalog: [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles)
- 🧩 Nodes: [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes)
- 🏠 Umbrella: [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp)
---

## 🐦 About SuzumeMCP

**SuzumeMCP** is an open-source, self-hosted MCP (Model Context Protocol) ecosystem — *MCP, from any device.* It brings together a single **Server**, the outbound-only **Suzume Node Protocol** (`v0.2.0`), the administrative **consoles**, and a catalog of **Nodes** that let any device or service join a Server safely.

### 🏠 Repositories

| Repository | Role |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization profile and shared community health files (Issue / PR templates, security policy, contribution guide) |
| [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go engine, four Profiles (MCP / Console / API / Board), and the specifications in `docs/` |
| [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Official Suzume Node Protocol specification and machine-readable schema bundle (`v0.2.0`) |
| [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | Catalog registry of official and community Nodes (`registry.json`) |
| [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | Catalog of the administrative consoles — `console-web` and `console-cli` |
| [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | Administrator WebUI / PWA (Console Profile) |
| [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI-free administrator CLI with cross-OS builds |
| [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | Umbrella repository: overview, release & distribution architecture, and integrated Stable / PreRelease releases |
| [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | Landing page, documentation site, and auto-update JSON (`/update/stable.json`, `/update/prerelease.json`) |
| [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | APT repository metadata and public key for Debian / Ubuntu (`/apt/`) |
| [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | DNF/RPM repository metadata and public key for Fedora / RHEL (`/rpm/`) |

### 🌐 Distribution & documents

- Official site: <https://suzumemcp.dttjp.com> · Organization: <https://github.com/SuzumeMCP>
- Releases: <https://github.com/SuzumeMCP/suzumemcp/releases>
- Auto-update JSON: `https://suzumemcp.dttjp.com/update/stable.json`, `https://suzumemcp.dttjp.com/update/prerelease.json`
- Package repositories: `https://suzumemcp.dttjp.com/apt/` (APT), `https://suzumemcp.dttjp.com/rpm/` (DNF/RPM)
- Shared conventions: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) · [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🤝 Contributing

- [Contributing guide](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) (Apache License 2.0 + DCO sign-off)
- [Support](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) · [Security policy](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 🐤 Self-hosted only

SuzumeMCP is **self-hosted software**. There is **no official cloud, hosted, or managed SaaS edition** of SuzumeMCP, and the SuzumeMCP Organization does not operate or endorse any third-party hosted service that uses the SuzumeMCP name.

- ✅ Running SuzumeMCP on your own servers, modifying it, embedding it in your own products, or offering it to your own customers or employees is welcome under the Apache License 2.0 — including use by reputable companies.
- ⚠️ If you run a service based on SuzumeMCP, do not present it as an official SuzumeMCP service or imply endorsement, partnership, or affiliation.
- 🚫 Under **Apache License 2.0 Section 6**, the "SuzumeMCP" name, wordmark, and logos may not be used in the name, domain, or branding of a hosted service, or in claims of official endorsement / affiliation, without prior written permission. See [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) and [NOTICE](NOTICE).

## 📜 License

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
