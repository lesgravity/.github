<div align="center">

<a href="https://github.com/lesgravity/Lessgravity">
  <img src="./assets/hero-banner.svg" alt="Lessgravity — Zero Gravity. Unlimited AI Control." width="100%" />
</a>

<br/>

[![Desktop Release](https://img.shields.io/github/v/release/lesgravity/Lessgravity?label=Desktop%20%2F%20Web&color=7c3aed&style=for-the-badge&logo=electron&logoColor=white)](https://github.com/lesgravity/Lessgravity/releases)
[![Engine Release](https://img.shields.io/github/v/release/lesgravity/lessgravity-engine?label=Engine%20Docker&color=10b981&style=for-the-badge&logo=docker&logoColor=white)](https://github.com/lesgravity/lessgravity-engine/releases)
[![Antigravity Plugin](https://img.shields.io/github/v/release/lesgravity/lessgravity-antigravity-fix?label=Antigravity%20Fix&color=0ea5e9&style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://github.com/lesgravity/lessgravity-antigravity-fix/releases)
[![Multi-Arch](https://img.shields.io/badge/Arch-amd64%20%C2%B7%20arm64-6366f1?style=for-the-badge)](https://github.com/lesgravity/lessgravity-engine/pkgs/container/lessgravity-engine)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge)](https://github.com/lesgravity/Lessgravity/blob/main/LICENSE)

<br/>

> **Один автономный центр управления для всех ваших AI-моделей, локальных LLM, аккаунтов, харнессов и плагинов — на вашем сервере, 24/7, без лимитов экосистем и сетевых границ.**

</div>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Главные репозитории

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/lesgravity/Lessgravity">🖥️ Lessgravity — Desktop &amp; Web Shell</a></h3>
      <p>
        <a href="https://github.com/lesgravity/Lessgravity/releases"><img src="https://img.shields.io/github/v/release/lesgravity/Lessgravity?color=7c3aed&label=release" alt="Lessgravity release"/></a>
        <img src="https://img.shields.io/badge/Electron%2035-React%2019-47848f" alt="Electron + React"/>
        <img src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-Web-8b5cf6" alt="Cross-platform"/>
      </p>
      <p>Флагманский кросс-AI клиент и панель управления движком с интерфейсом нового поколения.</p>
      <ul>
        <li><strong>Платформа харнессов в чате</strong> — встроенный <strong>Vanilla</strong> + подключаемые <strong>Claude Code · Codex · OpenCode · Gemini CLI</strong> (в песочнице или на ПК) через единый роутинг движка.</li>
        <li><strong>Агентское рабочее пространство</strong> — субагенты с выбором модели и общими чатами, очередь <em>Pull Messages</em>, мульти-терминалы, предпросмотр и Drag-and-Drop из песочницы.</li>
        <li><strong>Мультивалютная аналитика и локальные LLM</strong> — живые квоты (5ч + неделя), балансы, расходы 24ч / 14д и автопоиск Ollama / LM Studio на сервере и ПК.</li>
        <li><strong>Плагины и харнессы</strong> — нативные плагины для Vanilla и каждого харнесса, авто-иконки, теги, сортировка GitHub и редактор настроек.</li>
      </ul>
      <p>
        <a href="https://github.com/lesgravity/Lessgravity/releases/latest"><strong>Скачать Desktop-релиз →</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/lesgravity/lessgravity-engine">⚙️ lessgravity-engine — AI Gateway &amp; Agent Engine</a></h3>
      <p>
        <a href="https://github.com/lesgravity/lessgravity-engine/releases"><img src="https://img.shields.io/github/v/release/lesgravity/lessgravity-engine?color=10b981&label=docker" alt="Engine release"/></a>
        <img src="https://img.shields.io/badge/Node.js%2022-Fastify-339933" alt="Node + Fastify"/>
        <img src="https://img.shields.io/badge/PostgreSQL-bwrap%20%C2%B7%20sing--box-336791" alt="PostgreSQL + bwrap + sing-box"/>
      </p>
      <p>Автономный self-hosted сервер 24/7 в одном Docker-образе со встроенным Web UI.</p>
      <ul>
        <li><strong>Единый мультипротокольный AI-шлюз</strong> — <code>/v1/messages</code>, <code>/v1/responses</code>, <code>/v1/chat/completions</code>, <code>/v1beta</code> с авторотацией аккаунтов, failover, граф-оркестраторами и эфемерными <code>lg_gw_*</code> токенами.</li>
        <li><strong>Прокси-роутер <code>sing-box</code> / <code>xray</code></strong> — HTTP, SOCKS5, VLESS Reality (<code>finalmask</code>), SS, Trojan, Hysteria2, строгая изоляция «1 IP на провайдера» и DoH.</li>
        <li><strong>Изоляция песочницы <code>bwrap</code> + UID jail</strong> — mount/PID/IPC/UTS namespaces, сброс capabilities, защита симлинков и командно-индексированные терминалы.</li>
        <li><strong>Multi-user RBAC &amp; автономный Self-Updater</strong> — роли, персональные ключи, AES-256-GCM vault в PostgreSQL и автообновление с откатом.</li>
      </ul>
      <p>
        <a href="https://github.com/lesgravity/lessgravity-engine/pkgs/container/lessgravity-engine"><strong>Образ Docker (GHCR) →</strong></a>
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Официальные плагины и платформы расширений

<table>
  <tr>
    <td width="100%" valign="top">
      <h3><a href="https://github.com/lesgravity/lessgravity-antigravity-fix">🧩 lessgravity-antigravity-fix — Official Google Antigravity Bridge</a></h3>
      <p>
        <a href="https://github.com/lesgravity/lessgravity-antigravity-fix/releases"><img src="https://img.shields.io/github/v/release/lesgravity/lessgravity-antigravity-fix?color=0ea5e9&label=plugin" alt="Plugin release"/></a>
        <a href="https://github.com/lesgravity/lessgravity-antigravity-fix/actions/workflows/test.yml"><img src="https://github.com/lesgravity/lessgravity-antigravity-fix/actions/workflows/test.yml/badge.svg" alt="CI Tests"/></a>
        <img src="https://img.shields.io/badge/dependencies-0-10b981" alt="Zero dependencies"/>
        <img src="https://img.shields.io/badge/mode-fail--closed-7c3aed" alt="Fail-closed"/>
      </p>
      <p>
        Прослойка-эталон для работы с <strong>Google Antigravity</strong> без форка и без единой правки оригинального расширения:
        pure-Node загрузчик официального VSIX <code>google.google-antigravity</code>, прямой JS re-export <code>activate()</code>/<code>deactivate()</code>,
        нативный ConnectRPC-мост в <code>agy --hub</code> (<code>StreamModelResponse</code> / <code>GetModelResponse</code>),
        динамический резолв моделей (включая <code>gemini-4-neon</code> и effort-уровни) через <code>GetCascadeModelConfigData</code>,
        изолированный <code>HOME</code> на каждый аккаунт, прозрачный OAuth/квоты/выход и оффлайн-откат версий.
      </p>
      <p>
        <strong>Установка в Lessgravity:</strong> <code>Плагины и Харнессы → Lessgravity · Vanilla → Установить плагин → https://github.com/lesgravity/lessgravity-antigravity-fix</code>
      </p>
    </td>
  </tr>
</table>

### Платформа харнессов и нативных плагинов

| Уровень | Что даёт разработчикам и пользователям |
| :--- | :--- |
| **Нативные плагины Lessgravity (`Vanilla`)** | Формат `lessgravity-plugin.json`: 4 среды (`sandbox`, `server`, `desktop`, `cross-platform`), 24/7-сервисы (**Для всех** / **Для себя**), `provider.beforeRequest` middleware, HTTP-маршруты, MCP, скиллы и `settingsSchema`. |
| **Подключаемые харнессы** | **Claude Code**, **OpenAI Codex**, **OpenCode**, **Gemini CLI** устанавливаются по желанию в изолированную среду Engine (или запускаются на ПК), а их плагины ставятся нативно внутрь выбранного харнесса без прослоек совместимости. |
| **Единый роутинг моделей** | Любой харнесс получает доступ к моделям строго через шлюз Engine (`lg_gw_*`, `gateway_only`) — прокси, балансировка аккаунтов, квоты и failover работают одинаково для Vanilla, харнессов и внешних IDE. |
| **Каталог плагинов GitHub** | Добавьте топик **`lessgravity-plugin`** в свой репозиторий — он автоматически окажется в топе поиска плагинов Lessgravity с автоподгрузкой иконки и тегов. |

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Архитектура экосистемы

```mermaid
flowchart TB
    subgraph Clients["Клиенты"]
        Desktop["🖥️ Lessgravity Desktop\n(Electron 35 · macOS / Win / Linux)"]
        Web["🌐 Embedded Web UI\n(React 19 · любой браузер)"]
        API["🔌 Внешние IDE и CLI\n(Anthropic / OpenAI / Responses / Gemini)"]
    end

    subgraph Engine["⚙️ Lessgravity Engine (Docker 24/7 · Node 22 + Fastify)"]
        Gateway["Unified AI Gateway & Router\n(Failover · Quotas · Graph Orchestrator · FX)"]
        Harnesses["Agent Core (Vanilla) & Harnesses\n(Claude Code · Codex · OpenCode · Gemini CLI)"]
        Sandbox["Strict Sandbox (bwrap + UID jail)\n(Multi-Terminals · Subagents · MCP)"]
        Plugins["Native Plugins v2 Workers\n(global / user 24/7 · Provider Middleware)"]
        Singbox["Anti-Block Router (sing-box / xray)\n(1-IP Isolation · VLESS Reality · DoH)"]
        DB[("PostgreSQL + Encrypted Vault")]
    end

    subgraph Providers["☁️ AI Провайдеры и локальные LLM"]
        Google["Google Antigravity / Gemini"]
        Claude["Anthropic / Claude"]
        OpenAI["OpenAI / Codex / Copilot"]
        Local["Ollama · LM Studio · vLLM · DeepSeek · OpenRouter"]
    end

    Desktop <-->|"HTTP / WS + PC Bridge"| Gateway
    Desktop <-->|"Sessions & Harnesses"| Harnesses
    Web <--> Gateway
    API --> Gateway

    Gateway <--> DB
    Harnesses <-->|"Scoped lg_gw_* token"| Gateway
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

## Поддерживаемые провайдеры и стандарты

<div align="center">

![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-22d3ee?style=flat-square&logo=google&logoColor=090a13)
![Anthropic Claude](https://img.shields.io/badge/Anthropic%20Claude-d97757?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI & Codex](https://img.shields.io/badge/OpenAI%20%2F%20Codex-10a37f?style=flat-square&logo=openai&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285f4?style=flat-square&logo=googlegemini&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-181717?style=flat-square&logo=githubcopilot&logoColor=white)
![DeepSeek](https://img.shields.io/badge/DeepSeek-4d6bfe?style=flat-square)
![ZCode / GLM](https://img.shields.io/badge/ZCode%20%2F%20GLM-6366f1?style=flat-square)
![OpenRouter](https://img.shields.io/badge/OpenRouter-7c3aed?style=flat-square)
![Local LLMs](https://img.shields.io/badge/Ollama%20%C2%B7%20LM%20Studio%20%C2%B7%20vLLM-10b981?style=flat-square)
![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-0ea5e9?style=flat-square)

</div>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Запуск за 60 секунд

### 1. Поднимите Lessgravity Engine в Docker

```bash
docker pull ghcr.io/lesgravity/lessgravity-engine:latest
```

Подробный `docker-compose.yml` и настройка `.env` — в репозитории [**`lesgravity/lessgravity-engine`**](https://github.com/lesgravity/lessgravity-engine). После старта Web UI доступен сразу по адресу сервера, а Desktop-приложение подключается в один клик.

### 2. Скачайте Desktop-приложение

Готовые сборки для **macOS (Apple Silicon / Intel)**, **Windows** и **Linux** публикуются автоматически при каждом релизе:

> **[→ Перейти к релизам Lessgravity Desktop](https://github.com/lesgravity/Lessgravity/releases/latest)**

### 3. Подключите плагины и харнессы

Откройте **Плагины и Харнессы** в приложении, чтобы установить нативные плагины Lessgravity (например, `https://github.com/lesgravity/lessgravity-antigravity-fix`) или подключить **Claude Code / Codex / OpenCode / Gemini CLI**.

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Инженерные принципы

- **Двузначная совместимость `MAJOR.MINOR`** — клиент и сервер с одинаковым `MAJOR` гарантированно совместимы; обновления доставляются автоматически с защитой от повторных загрузок и автооткатом.
- **Безопасность по умолчанию** — шифрованный vault в PostgreSQL, изоляция `bwrap` + unique-UID на уровне ядра Linux, scoped `lg_gw_*` токены для харнессов, SSRF-фильтры и fail-closed middleware.
- **Автономность 24/7** — сессии, квоты, плагины и прокси-маршрутизация живут на сервере; Desktop-приложение можно закрыть в любой момент и вернуться с любого устройства.
- **Открытый исходный код** — все ключевые компоненты распространяются под лицензией MIT с открытыми автотестами и прозрачным CI/CD.

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<div align="center">

**[Desktop & Web](https://github.com/lesgravity/Lessgravity)** · **[Engine Server](https://github.com/lesgravity/lessgravity-engine)** · **[Antigravity Fix Plugin](https://github.com/lesgravity/lessgravity-antigravity-fix)** · **[Docker Packages](https://github.com/orgs/lesgravity/packages)** · **[Contributing](https://github.com/lesgravity/.github/blob/main/CONTRIBUTING.md)** · **[Code of Conduct](https://github.com/lesgravity/.github/blob/main/CODE_OF_CONDUCT.md)** · **[Security Policy](https://github.com/lesgravity/.github/blob/main/SECURITY.md)**

<sub>Built with precision by <strong>Lessgravity</strong> · Open-Source under MIT License</sub>

</div>
