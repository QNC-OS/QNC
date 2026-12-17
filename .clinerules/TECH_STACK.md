# Technology Stack (QNC)

## 1. Языки и среды выполнения (весь стек QNC)

- **Python 3.11** — через **Pixi** (`pixi.toml`, `pixi.lock`), единая среда для всего репозитория
- **Go 1.27+** — Core API (`QNCApp/services/go`)
- **Dart / Flutter** — клиент (`QNCApp/apps/client`), SDK через FVM

## 2. Python / Backend (`QNCApp/services/python`)

- **FastAPI** — веб-фреймворк для сервисов (включая `scientific_parser`)
- **uvicorn** — ASGI-сервер
- **ClearML** — трекинг ML-экспериментов, версионирование датасетов

## 3. Go Core API (`QNCApp/services/go`)

- **Go 1.27** — Core API, роутинг, аутентификация, бизнес-логика, прокси к Python/ClickHouse

## 4. Flutter / Client (`QNCApp/apps/client`)

- [**DivKit**](https://pub.dev/packages/divkit) — декларативное описание UI-экранов
- [**yx_state**](https://pub.dev/packages/yx_state) — управление состоянием
- [**yx_scope**](https://pub.dev/packages/yx_scope) — scoping/области видимости
- [**yx_navigation**](https://pub.dev/packages/yx_navigation) — навигация

## 5. Хранение данных и аналитика (весь стек QNC)

- **YTsaurus** — хранение больших датасетов и артефактов ClearML (сырые события парсинга, исторические данные). Не заменяет PostgreSQL.
- **PostgreSQL** — метаданные ClearML, пользовательские профили, сессии, конфигурации (OLTP, транзакции).
- **ClickHouse** — columnar OLAP для time-series, агрегации событий VK/Telegram/YouTube, ML-метрик, дашбордов. Встроенное векторное хранилище через тип `Vec()` (similarity search). Используется в `QNCApp/services/go`, `QNCApp/services/python` и связанных сервисах.
- **Grafana + ClickHouse plugin** — дашборды технических метрик: query latency, insert rate, cache hit ratio, системные метрики ClickHouse. Мониторинг состояния аналитического хранилища и сервисов QNC.

## 6. Интеграции между сервисами

- Flutter → только Go API (не прямо к Python/ML)
- Go API ↔ Python-воркеры через REST/HTTP или gRPC
- Go API → ClickHouse (нативный клиент)
- Python → ClickHouse (нативный драйвер)
- Grafana ← ClickHouse (плагин источника данных)
- ClearML сервер — PostgreSQL для метаданных + YTsaurus для датасетов/артефактов

## 7. Социальные сети — парсинг контента

- VK (первая платформа) — VK API `wall.get`, `groups.getById` и т.д.
- Telegram (планируется, парсинг) — **Telethon** (парсинг публичных каналов и чатов от имени пользователя)
- YouTube (планируется) — **yt-dlp** (бесплатно, без YouTube Data API v3 и квоты)

## 8. Боты Telegram — управление собственными ботами

- **aiogram 3.x** — работа с собственными ботами Telegram (команды, уведомления, вебхуки/пуллинг). Интегрируется с FastAPI через `asyncio`. Не используется для парсинга публичных каналов (для этого — Telethon, см. раздел 7).

## 9. Линтеры и статический анализ

### Python

- **ruff** — линтинг и форматирование Python (`pixi run ruff check .`, `pixi run ruff format`)
- **pyright** — статическая проверка типов от Microsoft (альтернатива mypy, лучшая интеграция с VS Code)
- **mypy** — статическая проверка типов (опционально, для Pydantic моделей)
- **pytest** — unit-тесты (`pixi run pytest`)
- **hypothesis** — property-based тестирование (инварианты на генеративных входах, дополняет `pytest`)

### Markdown

- **markdownlint** (DavidAnson.vscode-markdownlint) — линтинг `.md` файлов, включая `.clinerules/*.md`

### Flutter/Dart

- **flutter_lints** — официальные линты Flutter (`fvm dart analyze`)
- **flutter_test** — unit-тесты (`fvm flutter test`)

### Go

- **go vet** — статический анализ Go (`go vet ./...`)
- **govulncheck** — проверка уязвимостей зависимостей (`govulncheck ./...`)
- **go test** — unit-тесты (`go test ./...`)

## 10. Техническая документация (DOCS/AGENTS/)

Вся пользовательская техническая документация по QNCApp хранится в `DOCS/AGENTS/`:

| Файл | Назначение |
| ---- | ---------- |
| `DOCS/AGENTS/QUICKSTART.md` | Инструкция по запуску с нуля (установка, подмодули, стек, линтинг, troubleshooting) |
| `DOCS/AGENTS/ARCHITECTURE.MD` | Спецификация интерфейсов сервисов, схема БД (`go_schema` / `py_schema`), мягкое удаление, application-level references, миграции, безопасность |
| `DOCS/AGENTS/TASKS.MD` | Список атомарных задач с критериями готовности (чек-лист исполнителя) |
| `DOCS/AGENTS/DEV_ROADMAP.MD` | Стратегический план развития на 3–6 месяцев (этапы, вехи, временные горизонты) |

**Правило:** `.clinerules/` содержит правила разработки (как работать с репозиторием). `DOCS/AGENTS/` содержит описание системы (что представляет собой репозиторий). Дорожная карта и задачи не дублируются в `QUICKSTART.md`.
