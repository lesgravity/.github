# Участие в разработке проектов Lessgravity

Спасибо за интерес к экосистеме **Lessgravity**! Перед отправкой PR ознакомьтесь с [Кодексом поведения](./CODE_OF_CONDUCT.md) и [Политикой безопасности](./SECURITY.md).

## Репозитории

- **[lesgravity/Lessgravity](https://github.com/lesgravity/Lessgravity)** — Electron + React Desktop и Web-клиент (`npm run typecheck && npm run build`).
- **[lesgravity/lessgravity-engine](https://github.com/lesgravity/lessgravity-engine)** — Node.js + Fastify + PostgreSQL AI-шлюз, агентный движок, харнессы и песочница (`cd engine && npm run typecheck && npm run build && npm test`).
- **[lesgravity/lessgravity-antigravity-fix](https://github.com/lesgravity/lessgravity-antigravity-fix)** — официальный VSIX/ConnectRPC плагин Google Antigravity (`npm test`, 0 зависимостей).

## Общие правила

1. Создавайте ветку от `main` и оформляйте один PR на одну логическую задачу.
2. Не коммитьте секреты, API-ключи, OAuth-токены, прокси-учётки, абсолютные локальные пути и сборочные артефакты (`dist/`, `web-dist/`).
3. Подтверждайте исправления багов и правок безопасности автотестами.
4. Критические уязвимости отправляйте строго приватно через **Security → Advisories → Report a vulnerability**.
