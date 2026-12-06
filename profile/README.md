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

> **Один автономный центр управления для всех ваших AI-моделей, аккаунтов, агентов и плагинов — полностью на вашем сервере, 24/7, без лимитов экосистем и сетевых границ.**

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
        <li><strong>Агентское рабочее пространство</strong> — чат с thinking/signatures, интерактивные вопросы, очередь <em>Pull Messages</em>, мульти-терминалы и diff-просмотрщик.</li>
        <li><strong>Мультивалютная аналитика квот</strong> — живые квоты (5ч + неделя), балансы, расходы 24ч / 14д и обзор квот по пользователям.</li>
        <li><strong>Менеджер плагинов и скиллов</strong> — установка из GitHub и локальных папок, <em>Для себя 24/7</em> и <em>Для всех</em>, совместимость с Claude Code.</li>
        <li><strong>PC Bridge &amp; импорт сессий</strong> — безопасный доступ к локальным проектам с подтверждением и перенос истории из других AI-клиентов.</li>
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
        <img src="https://img.shields.io/badge/PostgreSQL-sing--box-336791" alt="PostgreSQL + sing-box"/>
      </p>
      <p>Автономный self-hosted сервер 24/7 в одном Docker-образе со встроенным Web UI.</p>
      <ul>
        <li><strong>Унифицированный AI-шлюз</strong> — OpenAI, Anthropic и Gemini API с авторотацией пулов аккаунтов, умным failover и учётом кэш-токенов.</li>
        <li><strong>Антиблокировочный роутер <code>sing-box</code></strong> — HTTP, SOCKS5, VLESS Reality, Shadowsocks, Trojan, Hysteria2, подписки и привязка стран/прокси к аккаунтам.</li>
        <li><strong>Изолированные песочницы и оркестратор</strong> — jail-контейнеры проектов, субагенты, живой MCP, хуки и автоматическое сжатие контекста.</li>
        <li><strong>Multi-user RBAC &amp; Self-Updater</strong> — роли, персональные ключи, шифрованное хранилище в PostgreSQL и обновление сервера в 1 клик.</li>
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

## Официальные плагины и Plugin Platform v2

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
        изолированный <code>HOME</code> на каждый аккаунт из раздела «Аккаунты», прозрачный OAuth/квоты/выход и оффлайн-откат версий.
      </p>
      <p>
        <strong>Установка в Lessgravity:</strong> <code>Плагины → Импорт → https://github.com/lesgravity/lessgravity-antigravity-fix</code>
      </p>
    </td>
  </tr>
</table>

### Возможности Plugin Platform v2

| Уровень | Что даёт разработчикам и пользователям |
| :--- | :--- |
| **Области установки 24/7** | **Для всех (`global`)** — общий сервис для команды; **Для себя (`user`)** — изолированный раннер пользователя на сервере, который работает даже при выключенном ПК. |
| **4 среды выполнения (`runtime`)** | `sandbox` (скиллы, правила, MCP, субагенты) · `server` (изолированный воркер 24/7, боты, webhooks) · `desktop` (VSIX / локальные утилиты) · `cross-platform` (серверное ядро + desktop-ассеты). |
| **Provider Middleware** | Перехват `beforeRequest` / `afterResponse`, подмена транспорта/заголовков (`replaceHeaders`), делегирование OAuth, синхронизации квот и fail-closed защита. |
| **Совместимость с Claude Code** | Нативная поддержка `.claude-plugin/plugin.json`, `SKILL.md`, `commands/*.md`, `agents/*.md`, `rules/*.md`, `.mcp.json` и `hooks/hooks.json`. |
| **Каталог плагинов GitHub** | Добавьте топик **`lessgravity-plugin`** в свой репозиторий — он автоматически окажется в топе встроенного поиска плагинов Lessgravity. |

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Архитектура экосистемы

```mermaid
flowchart TB
    subgraph Clients["Клиенты"]
        Desktop["🖥️ Lessgravity Desktop\n(Electron 35 · macOS / Win / Linux)"]
        Web["🌐 Embedded Web UI\n(React 19 · любой браузер)"]
        API["🔌 Внешние IDE и скрипты\n(OpenAI / Anthropic / Gemini API)"]
    end

    subgraph Engine["⚙️ Lessgravity Engine (Docker 24/7 · Node 22 + Fastify)"]
        Gateway["AI Gateway & Multi-Account Router\n(Failover · Quotas · Multi-Currency Pricing)"]
        Agent["Agent Core & Orchestrator\n(Jailed Sandbox · Multi-Terminals · MCP · Skills)"]
        Plugins["Plugin Platform v2 Workers\n(global / user 24/7 · Provider Middleware)"]
        Singbox["Anti-Block Router (sing-box)\n(VLESS Reality · SS · Trojan · Hysteria2)"]
        DB[("PostgreSQL + Encrypted Vault")]
    end

    subgraph Extensions["🧩 Официальные и сторонние плагины"]
        AgyFix["lessgravity-antigravity-fix\n(Unmodified VSIX + agy --hub ConnectRPC)"]
        Community["Claude Code / Lessgravity Plugins\n(Bots · Skills · MCP · Webhooks)"]
    end

    subgraph Providers["☁️ AI Провайдеры"]
        Google["Google Antigravity / Gemini"]
        Claude["Anthropic / Claude"]
        OpenAI["OpenAI / Codex / Copilot"]
        More["DeepSeek · ZCode · GLM · OpenRouter · Custom"]
    end

    Desktop <-->|"HTTP / WS + PC Bridge"| Gateway
    Desktop <-->|"Sessions & Sandbox"| Agent
    Web <--> Gateway
    API --> Gateway

    Gateway <--> DB
    Agent <--> Gateway
    Agent <--> Plugins
    Gateway <-->|"Fail-closed middleware"| Plugins
    Plugins <--> AgyFix
    Plugins <--> Community

    AgyFix -->|"Native agy --hub"| Google
    Gateway --> Singbox
    Singbox --> Claude
    Singbox --> OpenAI
    Singbox --> More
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
![xAI & Kimi](https://img.shields.io/badge/xAI%20%C2%B7%20Kimi%20%C2%B7%20Custom-334155?style=flat-square)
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

Подробный `docker-compose.yml` и настройка `.env` — в репозитории [**`lesgravity/lessgravity-engine`**](https://github.com/lesgravity/lessgravity-engine). После старта Web UI доступен сразу по адресу сервера, а Desktop-приложение подключается к нему в один клик.

### 2. Скачайте Desktop-приложение

Готовые сборки для **macOS (Apple Silicon / Intel)**, **Windows** и **Linux** публикуются автоматически при каждом релизе:

> **[→ Перейти к релизам Lessgravity Desktop](https://github.com/lesgravity/Lessgravity/releases/latest)**

### 3. Подключите официальные плагины

Откройте **Плагины → Импорт** в приложении и вставьте ссылку на любой плагин Lessgravity или Claude Code (например, `https://github.com/lesgravity/lessgravity-antigravity-fix`).

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

## Инженерные принципы

- **Двузначная совместимость `MAJOR.MINOR`** — клиент и сервер с одинаковым `MAJOR` гарантированно совместимы; несовместимость автоматически запускает безопасное обновление до последней общей версии.
- **Безопасность по умолчанию** — шифрованный vault в PostgreSQL, жёсткая изоляция песочниц и пользовательских плагинов, SSRF-фильтры, fail-closed middleware и запрет утечек секретов.
- **Автономность 24/7** — сессии, квоты, плагины и прокси-маршрутизация живут на сервере; Desktop-приложение можно закрыть в любой момент и вернуться с любого устройства.
- **Открытый исходный код** — все ключевые компоненты распространяются под лицензией MIT с открытыми автотестами и прозрачным CI/CD.

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<div align="center">

**[Desktop & Web](https://github.com/lesgravity/Lessgravity)** · **[Engine Server](https://github.com/lesgravity/lessgravity-engine)** · **[Antigravity Fix Plugin](https://github.com/lesgravity/lessgravity-antigravity-fix)** · **[Docker Packages](https://github.com/orgs/lesgravity/packages)** · **[Security Policy](https://github.com/lesgravity/.github/blob/main/SECURITY.md)**

<sub>Built with precision by <strong>Lessgravity</strong> · Open-Source under MIT License</sub>

</div>
