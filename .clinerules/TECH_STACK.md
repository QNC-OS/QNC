# Technology Stack (QNC)

## Python / Backend (`QNCApp/services/python`)

- **FastAPI** — веб-фреймворк для сервисов (включая `scientific_parser`)
- **uvicorn** — ASGI-сервер
- **YTsaurus** — хранилище больших датасетов и артефактов ClearML (не заменяет PostgreSQL; используется для хранения данных ClearML)
- **ClearML** — трекинг ML-экспериментов, версионирование датасетов
- **VK API** — парсинг постов из групп/страниц ВКонтакте

## Flutter / Client (`QNCApp/apps/client`)

- [**DivKit**](https://pub.dev/packages/divkit) — декларативное описание UI-экранов
- [**yx_state**](https://pub.dev/packages/yx_state) — управление состоянием
- [**yx_scope**](https://pub.dev/packages/yx_scope) — scoping/области видимости
- [**yx_navigation**](https://pub.dev/packages/yx_navigation) — навигация

## Интеграции

- Flutter → только Go API (не прямо к Python/ML)
- Go API ↔ Python-воркеры через REST/HTTP или gRPC
- ClearML сервер — PostgreSQL для метаданных + YTsaurus для датасетов/артефактов

## Социальные сети (парсер + планировщик)

- VK (первая платформа) — VK API `wall.get`, `groups.getById` и т.д.
- Telegram (планируется) — Bot API / Telethon / Pyrogram

### Линтеры и проверка кода (Python)

- **ruff** — линтинг и форматирование Python (`pixi run ruff check .`, `pixi run ruff format`)
- **pyright** — статическая проверка типов от Microsoft (альтернатива mypy, лучшая интеграция с VS Code)
- **mypy** — статическая проверка типов (опционально, для Pydantic моделей)
- **pytest** — unit-тесты (`pixi run pytest`)

### Линтеры и проверка кода (Markdown)

- **markdownlint** (DavidAnson.vscode-markdownlint) — линтинг `.md` файлов, включая `.clinerules/*.md`

### Линтеры и проверка кода (Flutter/Dart)

- **flutter_lints** — официальные линты Flutter (`fvm dart analyze`)
- **flutter_test** — unit-тесты (`fvm flutter test`)

### Линтеры и проверка кода (Go)

- **go vet** — статический анализ Go (`go vet ./...`)
- **govulncheck** — проверка уязвимостей зависимостей (`govulncheck ./...`)
- **go test** — unit-тесты (`go test ./...`)
