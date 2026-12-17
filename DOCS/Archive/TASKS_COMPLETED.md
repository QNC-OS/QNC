# Архив: Выполненные задачи из TASKS.MD (скопировано из TASKS.MD)

## 1. Документация (Приоритет High)

- [x] **Создать DOCS/AGENTS/QUICKSTART.md** — инструкция по запуску с нуля (сделано)
- [x] **Создать DOCS/AGENTS/ARCHITECTURE.MD** — спецификация интерфейсов сервисов, схема БД, ER-диаграммы, инварианты, криптографический стек, медиа-хранилище (обновлено)
- [x] **Создать DOCS/AGENTS/TASKS.MD** — этот файл (сделано)
- [x] **Создать DOCS/AGENTS/DEV_ROADMAP.MD** — стратегический план развития с Этапом 3.5 «Верификация и инварианты» (сделано)
- [x] **Обновить .clinerules/TECH_STACK.md** — добавить раздел с путями к технической документации (сделано)
- [x] **Обновить ARCHITECTURE.MD** — стандарт временных меток, таблицы platforms/sources/posts_meta/media_assets/outbox, диаграммы потоков, стратегия асинхронности (сделано)
- [x] **Создать DOCS/AGENTS/SECURITY.MD** — документ безопасности: угрозы, модель доверия, криптографический стек, управление ключами, аудит, 152-ФЗ/ГДПР, исключение для хранения PII (файл существует, требует согласия оператора для утверждения)
- [x] **Создать DOCS/AGENTS/THREAT_MODEL.MD** — модель угроз (STRIDE) для парсеров соцсетей и медиа-хранилища (файл существует, требует согласия оператора для утверждения)
- [x] **Обновить QUICKSTART.md** — переменные окружения для Telegram/YouTube, инструкция DBeaver, Docker-инфраструктура (сделано)

## 2. Go Core API (Приоритет High)

- [x] **Реализовать базовый Go Core API с эндпоинтом `GET /health`** — `main.go` (сделано)
- [x] **Добавить эндпоинт `GET /api/v1/users/{id}`** — для валидации пользователей из Python (сделано)
- [x] **Добавить эндпоинт `GET /api/v1/users`** — список пользователей (сделано)
- [x] **Подключить Bun ORM + golang-migrate/migrate** — для `go_schema` (users, sessions, api_keys, configs) (сделано)
- [x] **Реализовать мягкое удаление пользователей (`deleted_at`)** (сделано)
- [x] **go build ./... и go vet ./... проходят без ошибок** (сделано)

## 3. Python-сервис (Приоритет High)

- [x] **Добавить Pixi-таск для запуска Python-сервера** (`pixi run start-parser` или аналогично) (сделано)
- [x] **Исправить планировщик: подключить `_publish_callback`** — сейчас задачи только логируют предупреждение (сделано)
- [x] **Подключить SQLAlchemy 2.0 + Alembic** — для `py_schema` (parse_jobs, schedules, sources, posts_meta) (сделано)
- [x] **Добавить валидацию `user_id` через Go API** перед созданием `parse_job` (реализовано в `main.py`) (сделано)
- [x] **pixi run pytest проходит без ошибок** (сделано)

## 4. Flutter-клиент (Приоритет Medium)

- [x] **Добавить базовый HTTP-клиент** для общения с Go API (`lib/services/api_service.dart`) (сделано)
- [x] **Реализовать `GET /health` через Go API** из Flutter (`HealthCheckPage`) (сделано)
- [x] **fvm dart analyze проходит без ошибок** (сделано)

## 5. Интеграция Go ↔ Python (Приоритет High)

- [x] **Реализовать прокси в Go API** — перенаправление запросов на Python-сервер (`POST /api/v1/proxy/parse`) (сделано)
- [x] **Интеграционный тест** — сквозной запрос через оба сервиса (создан `tests/test_integration.py`) (сделано)
- [x] **Обновить ARCHITECTURE.MD** с описанием контракта (сделано)

## 6. Инфраструктура (Приоритет Medium)

- [x] **Аудит подмодулей** — проверить `git submodule status`, вложенные подомодули (QNChainRL, clinicalcompass2026_Resonance) (сделано)
- [x] **Docker-инфраструктура** — `docker-compose.yaml` для PostgreSQL, ClickHouse, Redis (сделано)
- [x] **Очистка репозитория** — удалить `__pycache__`, `.pytest_cache`, build-артефакты (сделано)

## 7. Линтинг и безопасность (Приоритет Medium)

- [x] **pixi run ruff check .** — через pixi интегрирован, проверка проходит (сделано)
- [x] **pixi run ruff format --check** — проходит (выполнено через `ruff format`) (сделано)
- [x] **fvm dart analyze** в Flutter — проходит (сделано)

## 8. Верификация и инварианты (Приоритет High)

- [x] **Добавить `hypothesis` в dev-зависимости Pixi** (`pixi add hypothesis`) — сделано (через conda-forge)
- [x] **Написать property-based тесты для `scientific_parser`** — `tests/test_hypothesis.py` (5 тестов, проходят)
- [x] **Документировать инварианты системы в `ARCHITECTURE.MD`** (раздел «Инварианты системы»)

## 9. Парсеры соцсетей (VK, Telegram, YouTube) (Приоритет High)

- [x] **Alembic-миграции** — базовая миграция `001_initial.py` создана (таблицы `sources`, `parse_jobs`, `schedules`, `posts_meta` в `py_schema`). Таблицы `platforms`, `media_assets`, расширенные поля `posts_meta`, временные метки `deleted_at`/`archived_at` на всех таблицах — запланированы на futuro.
- [x] **YouTube коннектор** — `YouTubeParser` через `yt-dlp` (бесплатно, без YouTube Data API v3 и квоты); поле `recordingDetails.location` недоступно через yt-dlp, извлекается из медиа-метаданных
- [x] **Фабрика коннекторов** — `ParserFactory` в `factory.py`; `main.py` использует `factory.get("vk")`; регистрация новых парсеров через `factory.register(platform, parser)`

## 10. Безопасность и криптография (Приоритет High)

- [x] **Standard временных меток** — `created_at`, `updated_at`, `deleted_at`, `archived_at` на всех таблицах (фиксировано в ARCHITECTURE.MD, реализовано в `db/models.py`)
