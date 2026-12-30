<div align="center">

<a href="https://github.com/lesgravity/Lessgravity">
  <img src="./assets/hero-banner.svg" alt="Lessgravity — Zero Gravity. Unlimited AI Control." width="100%" />
</a>

<p align="center">
  <a href="https://github.com/lesgravity"><img src="https://img.shields.io/badge/Language-English-7C3AED?style=for-the-badge" alt="English" /></a>
  <a href="https://github.com/lesgravity/.github/blob/main/profile/README.ru.md"><img src="https://img.shields.io/badge/Язык-Русский-1F2937?style=for-the-badge" alt="Русский" /></a>
</p>

[![Desktop Release](https://img.shields.io/github/v/release/lesgravity/Lessgravity?label=Desktop%20%2F%20Web&labelColor=0e0e12&color=27272e&style=for-the-badge&logo=electron&logoColor=white)](https://github.com/lesgravity/Lessgravity/releases)
[![Engine Release](https://img.shields.io/github/v/release/lesgravity/lessgravity-engine?label=Engine%20Docker&labelColor=0e0e12&color=27272e&style=for-the-badge&logo=docker&logoColor=white)](https://github.com/lesgravity/lessgravity-engine/releases)
[![Antigravity Fix](https://img.shields.io/github/v/release/lesgravity/antigravity-fix?label=Antigravity%20Fix&labelColor=0e0e12&color=27272e&style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://github.com/lesgravity/antigravity-fix/releases)
[![Harness Plugin](https://img.shields.io/badge/Harness%20Plugin-4%20CLIs-27272e?labelColor=0e0e12&style=for-the-badge)](https://github.com/lesgravity/lessgravity-harness-plugin)
[![Telegram Bot](https://img.shields.io/github/v/release/lesgravity/lessgravity-tg-bot?label=Telegram%20Bot&labelColor=0e0e12&color=27272e&style=for-the-badge&logo=telegram&logoColor=white)](https://github.com/lesgravity/lessgravity-tg-bot)
[![Multi-Arch](https://img.shields.io/badge/Arch-amd64%20%C2%B7%20arm64-27272e?labelColor=0e0e12&style=for-the-badge)](https://github.com/lesgravity/lessgravity-engine/pkgs/container/lessgravity-engine)
[![License: MIT](https://img.shields.io/badge/License-MIT-27272e?labelColor=0e0e12&style=for-the-badge)](https://github.com/lesgravity/Lessgravity/blob/main/LICENSE)

<br/>

> **A unified, self-hosted AI agent harness and control plane for all your models, local LLMs, accounts, CLI harnesses, MCP servers, and plugins — running 24/7 on your own server, without ecosystem lock-in or network borders.**

</div>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Core Repositories

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/lesgravity/Lessgravity">Lessgravity — Cross-AI Agent Harness (Desktop &amp; Web)</a></h3>
      <p>
        <a href="https://github.com/lesgravity/Lessgravity/releases"><img src="https://img.shields.io/github/v/release/lesgravity/Lessgravity?labelColor=0e0e12&color=27272e&label=release" alt="Lessgravity release"/></a>
        <img src="https://img.shields.io/badge/Electron%2035-React%2019-27272e?labelColor=0e0e12" alt="Electron + React"/>
        <img src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-Web-27272e?labelColor=0e0e12" alt="Cross-platform"/>
      </p>
      <p>Flagship cross-AI agent harness, client, and engine control plane in the signature <strong>Monolith Obsidian</strong> aesthetic.</p>
      <ul>
        <li><strong>In-chat harness platform</strong> — built-in <strong>Vanilla</strong> agent harness + pluggable <strong>Claude Code · Codex · OpenCode · Gemini CLI</strong> (in sandbox or on PC) through unified engine routing.</li>
        <li><strong>Agent workspace &amp; fast search</strong> — subagents with per-agent model selection, mini-chat tabs, full-content search/sorting and peer collaboration, prompt templates, <em>Pull Messages</em> queue, built-in Git panel, ANSI/SSH multi-terminals, inline previews, OS drag-and-drop, and windowed history for huge chats.</li>
        <li><strong>Multi-currency analytics &amp; local LLMs</strong> — inline account stats, live quotas (5h + weekly), balances, 24h / 14d spend, and auto-discovery of Ollama / LM Studio / llama.cpp on both server and PC.</li>
        <li><strong>Plugins, MCP &amp; harnesses</strong> — native plugins for Vanilla and each harness, standalone MCP servers, automatic GitHub icon fetching, tags, search sorting, and a built-in settings editor.</li>
        <li><strong>Multi-PC &amp; mobile web</strong> — PC Bridge connects any number of computers to one account (the agent picks the right target automatically), personal settings sync via the server across Desktop and Web, and the Web UI is mobile-ready.</li>
        <li><strong>Session import</strong> — migrate chats, execution steps, and files from Claude Code, Codex, OpenCode, Gemini CLI, Antigravity, Copilot (VS Code), and Z-Code.</li>
      </ul>
      <p>
        <a href="https://github.com/lesgravity/Lessgravity/releases/latest"><strong>Download Desktop Release →</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/lesgravity/lessgravity-engine">lessgravity-engine — AI Gateway &amp; Agent Engine</a></h3>
      <p>
        <a href="https://github.com/lesgravity/lessgravity-engine/releases"><img src="https://img.shields.io/github/v/release/lesgravity/lessgravity-engine?labelColor=0e0e12&color=27272e&label=docker" alt="Engine release"/></a>
        <img src="https://img.shields.io/badge/Node.js%2022-Fastify-27272e?labelColor=0e0e12" alt="Node + Fastify"/>
        <img src="https://img.shields.io/badge/PostgreSQL-bwrap%20%C2%B7%20sing--box-27272e?labelColor=0e0e12" alt="PostgreSQL + bwrap + sing-box"/>
      </p>
      <p>Autonomous 24/7 self-hosted server in a single Docker image with an embedded Web UI.</p>
      <ul>
        <li><strong>Unified multi-protocol AI gateway</strong> — <code>/v1/messages</code>, <code>/v1/responses</code>, <code>/v1/chat/completions</code>, and <code>/v1beta</code> with account rotation, failover, graph orchestrators, and ephemeral <code>lg_gw_*</code> tokens.</li>
        <li><strong>Proxy router <code>sing-box</code> / <code>xray</code></strong> — HTTP, SOCKS5, VLESS Reality (<code>finalmask</code>), SS, Trojan, Hysteria2, strict "1 IP per provider" isolation, and DoH.</li>
        <li><strong>Strict sandbox isolation <code>bwrap</code> + UID jail</strong> — mount/PID/IPC/UTS namespaces, capability dropping, read-only <code>/lg-temp</code> attachments, symlink guards, and persistent sandbox/PC/SSH terminals.</li>
        <li><strong>Multi-user RBAC &amp; autonomous Self-Updater</strong> — roles, multi-token API keys with expiry &amp; token limits, standalone MCP manager, AES-256-GCM vault in PostgreSQL, and self-updates with automatic rollback.</li>
      </ul>
      <p>
        <a href="https://github.com/lesgravity/lessgravity-engine/pkgs/container/lessgravity-engine"><strong>Docker Image (GHCR) →</strong></a>
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Official Plugins & Extension Platforms

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/lesgravity/antigravity-fix">antigravity-fix — Required Plugin for Google Antigravity</a></h3>
      <p>
        <a href="https://github.com/lesgravity/antigravity-fix/releases"><img src="https://img.shields.io/github/v/release/lesgravity/antigravity-fix?labelColor=0e0e12&color=27272e&label=plugin" alt="Plugin release"/></a>
        <img src="https://img.shields.io/badge/dependencies-0-27272e?labelColor=0e0e12" alt="Zero dependencies"/>
        <img src="https://img.shields.io/badge/install-automatic-27272e?labelColor=0e0e12" alt="Installed automatically"/>
      </p>
      <p>
        Routes all Antigravity requests, sign-ins, and quota checks through the <strong>official <code>agy</code> client</strong> — matching the original Antigravity with zero forks or patches.
        Protects accounts from bans, handles regional restrictions, and survives upstream Google updates via an official VSIX loader, a ConnectRPC bridge to <code>agy --hub</code>, per-account isolated <code>HOME</code>, and offline version rollback.
      </p>
      <p>
        <strong>Installed automatically</strong> on first Engine startup. Disabling or removing it requires confirmation: using Antigravity without it is unsafe.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/lesgravity/lessgravity-tg-bot">lessgravity-tg-bot — Server Telegram Bot</a></h3>
      <p>
        <a href="https://github.com/lesgravity/lessgravity-tg-bot/releases"><img src="https://img.shields.io/github/v/release/lesgravity/lessgravity-tg-bot?labelColor=0e0e12&color=27272e&label=plugin" alt="Plugin release"/></a>
        <img src="https://img.shields.io/badge/runtime-server%2024%2F7-27272e?labelColor=0e0e12" alt="Server 24/7"/>
      </p>
      <p>
        24/7 server plugin: API-token sign-in, full AI session control from Telegram, interactive PC Bridge approvals, unlimited multi-PC &amp; country-sorted proxy monitoring, live status dashboard, and 25 customizable notification events.
      </p>
      <p>
        <strong>Install:</strong> <code>Plugins → Install Plugin</code> → <code>https://github.com/lesgravity/lessgravity-tg-bot</code>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/lesgravity/lessgravity-harness-plugin">lessgravity-harness-plugin — Multi-Harness Integration</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Harnesses-Claude%20%C2%B7%20Codex%20%C2%B7%20OpenCode%20%C2%B7%20Gemini-27272e?labelColor=0e0e12" alt="4 Harnesses"/>
        <img src="https://img.shields.io/badge/Protocol-MCP%20%2B%20Skills-27272e?labelColor=0e0e12" alt="MCP + Skills"/>
      </p>
      <p>
        Official integration bundle for all 4 external CLI harnesses: a unified MCP server (<code>memory</code>, <code>plan</code>, <code>subagents</code>, <code>ask_user</code>, <code>terminal</code>, <code>pc_bridge</code>), native manifests, skills, and commands — automatically wired up by the Engine on harness launch.
      </p>
      <p>
        <strong>Auto-wired:</strong> built into <code>lessgravity-engine</code> for every supported harness.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/lesgravity/lessgravity-plugin-skills">lessgravity-plugin-skills — Plugin Authoring Skills</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Agent%20Skills-SKILL.md-27272e?labelColor=0e0e12" alt="Agent Skills"/>
        <img src="https://img.shields.io/badge/for-plugin%20authors-27272e?labelColor=0e0e12" alt="For plugin authors"/>
      </p>
      <p>
        A collection of Agent Skills that teaches your AI assistant how to write Lessgravity plugins: the <code>lessgravity-plugin.json</code> manifest, skills &amp; rules, MCP, hooks, server workers, settings, testing, and publishing.
      </p>
      <p>
        <strong>Usage:</strong> install the repository as a Lessgravity plugin or copy <code>skills/</code> into your harness.
      </p>
    </td>
  </tr>
</table>

### Harness & Native Plugin Platform

| Layer | What It Provides to Developers & Users |
| :--- | :--- |
| **Native Lessgravity Plugins (`Vanilla`)** | `lessgravity-plugin.json` format: 4 runtimes (`sandbox`, `server`, `desktop`, `cross-platform`), 24/7 services (**Global** / **Personal**), `provider.beforeRequest` middleware, HTTP routes, MCP, skills, and `settingsSchema`. |
| **Pluggable Harnesses** | **Claude Code**, **OpenAI Codex**, **OpenCode**, and **Gemini CLI** install into an isolated Engine environment (or run on your PC), automatically receive [`lessgravity-harness-plugin`](https://github.com/lesgravity/lessgravity-harness-plugin), and support installing their own native plugins. |
| **Unified Model Routing** | Every harness accesses models strictly through the Engine gateway (`lg_gw_*`, `gateway_only`) — proxies, account load balancing, quotas, and failover behave identically across Vanilla, harnesses, and external IDEs. |
| **GitHub Plugin Directory** | Add the **`lessgravity-plugin`** topic to your repository and it automatically appears in Lessgravity's plugin search with auto-fetched icons and tags. |

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Ecosystem Architecture

```mermaid
flowchart TB
    subgraph Clients["Clients"]
        Desktop["Lessgravity Desktop\n(Electron 35 · macOS / Win / Linux)"]
        Web["Embedded Web UI\n(React 19 · any browser)"]
        API["External IDEs & CLIs\n(Anthropic / OpenAI / Responses / Gemini)"]
    end

    subgraph Engine["Lessgravity Engine (Docker 24/7 · Node 22 + Fastify)"]
        Gateway["Unified AI Gateway & Router\n(Failover · Quotas · Graph Orchestrator · FX)"]
        Harnesses["Agent Core (Vanilla) & Harnesses\n(Claude Code · Codex · OpenCode · Gemini CLI)"]
        Sandbox["Strict Sandbox (bwrap + UID jail)\n(Multi-Terminals · Subagents · MCP)"]
        Plugins["Native Plugins v2 Workers\n(global / user 24/7 · Provider Middleware)"]
        Singbox["Anti-Block Router (sing-box / xray)\n(1-IP Isolation · VLESS Reality · DoH)"]
        DB[("PostgreSQL + Encrypted Vault")]
    end

    subgraph Providers["AI Providers & Local LLMs"]
        Google["Google Antigravity / Gemini"]
        Claude["Anthropic / Claude"]
        OpenAI["OpenAI / Codex / Copilot"]
        Local["Ollama · LM Studio · llama.cpp · DeepSeek · OpenRouter"]
    end

    Desktop <-->|"HTTP / WS + PC Bridge"| Gateway
    Desktop <-->|"Sessions & Harnesses"| Harnesses
    Web <--> Gateway
    API --> Gateway

    Gateway <--> DB
    Harnesses <-->|"Scoped lg_gw_* + Harness Plugin MCP"| Gateway
    Harnesses <--> Sandbox
    Harnesses <--> Plugins
    Gateway <-->|"Fail-closed middleware"| Plugins

    Plugins -->|"agy --hub"| Google
    Gateway --> Singbox
    Singbox --> Claude
    Singbox --> OpenAI
    Gateway --> Local
```

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Supported Providers & Standards

<div align="center">

![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-18181d?style=flat-square&logo=google&logoColor=e4e4ec)
![Anthropic Claude](https://img.shields.io/badge/Anthropic%20Claude-18181d?style=flat-square&logo=anthropic&logoColor=e4e4ec)
![OpenAI & Codex](https://img.shields.io/badge/OpenAI%20%2F%20Codex-18181d?style=flat-square&logo=openai&logoColor=e4e4ec)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-18181d?style=flat-square&logo=googlegemini&logoColor=e4e4ec)
![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-18181d?style=flat-square&logo=githubcopilot&logoColor=e4e4ec)
![DeepSeek](https://img.shields.io/badge/DeepSeek-18181d?style=flat-square)
![ZCode / GLM](https://img.shields.io/badge/ZCode%20%2F%20GLM-18181d?style=flat-square)
![OpenRouter](https://img.shields.io/badge/OpenRouter-18181d?style=flat-square)
![Local LLMs](https://img.shields.io/badge/Ollama%20%C2%B7%20LM%20Studio%20%C2%B7%20llama.cpp-18181d?style=flat-square)
![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-18181d?style=flat-square)

</div>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Up and Running in 60 Seconds

### 1. Start Lessgravity Engine in Docker

```bash
docker pull ghcr.io/lesgravity/lessgravity-engine:latest
```

See [**`lesgravity/lessgravity-engine`**](https://github.com/lesgravity/lessgravity-engine) for the full `docker-compose.yml` and `.env` guide. Once started, the embedded Web UI is immediately available at your server URL, and the Desktop app connects in one click.

### 2. Download the Desktop App

Prebuilt binaries for **macOS (Apple Silicon / Intel)**, **Windows**, and **Linux** are published automatically on every release:

> **[→ Go to Lessgravity Desktop Releases](https://github.com/lesgravity/Lessgravity/releases/latest)**

### 3. Add Plugins & Harnesses

The required [`antigravity-fix`](https://github.com/lesgravity/antigravity-fix) plugin is installed automatically by the Engine. Additional plugins (such as [`lessgravity-tg-bot`](https://github.com/lesgravity/lessgravity-tg-bot)) can be installed by repository URL in **Plugins & Harnesses**, where you can also enable **Claude Code / Codex / OpenCode / Gemini CLI**.

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Engineering Principles

- **Two-part `MAJOR.MINOR` compatibility** — any client and server sharing the same `MAJOR` version are guaranteed compatible; updates are delivered automatically with duplicate-download protection and rollback.
- **Secure by default** — encrypted PostgreSQL vault, Linux kernel `bwrap` + unique-UID isolation, scoped `lg_gw_*` harness tokens, SSRF filters, and fail-closed middleware.
- **24/7 autonomy** — sessions, quotas, plugins, and proxy routing live on the server; close the Desktop app anytime and resume from any device.
- **Open source** — all core components are MIT-licensed with open automated tests and transparent CI/CD.

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<div align="center">

**[Desktop & Web](https://github.com/lesgravity/Lessgravity)** · **[Engine Server](https://github.com/lesgravity/lessgravity-engine)** · **[Antigravity Fix](https://github.com/lesgravity/antigravity-fix)** · **[Telegram Bot](https://github.com/lesgravity/lessgravity-tg-bot)** · **[Harness Plugin](https://github.com/lesgravity/lessgravity-harness-plugin)** · **[Plugin Skills](https://github.com/lesgravity/lessgravity-plugin-skills)** · **[Docker Packages](https://github.com/orgs/lesgravity/packages)** · **[Contributing](https://github.com/lesgravity/.github/blob/main/CONTRIBUTING.md)** · **[Security Policy](https://github.com/lesgravity/.github/blob/main/SECURITY.md)**

<sub>Built with precision by <strong>Lessgravity</strong> · Open-Source under MIT License</sub>

</div>
