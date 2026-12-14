# QNC — Список задач (TASKS.MD)

Атомарные задачи для реализации архитектуры. Статус: [x] выполнено / [ ] не начато.

## 1. Документация (Приоритет High)

- [x] **Создать DOCS/AGENTS/QUICKSTART.md** — инструкция по запуску с нуля (сделано)
- [x] **Создать DOCS/AGENTS/ARCHITECTURE.MD** — спецификация интерфейсов сервисов, схема БД (сделано)
- [x] **Создать DOCS/AGENTS/TASKS.MD** — этот файл (сделано)
- [x] **Создать DOCS/AGENTS/DEV_ROADMAP.MD** — стратегический план развития (сделано)
- [x] **Обновить .clinerules/TECH_STACK.md** — добавить раздел с путями к технической документации (сделано)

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
- [ ] **govulncheck ./...** в Go (если установлен) (остается — опционально)
- [x] **fvm dart analyze** в Flutter — проходит (сделано)

## 8. Верификация и инварианты (Приоритет High)

- [ ] **Добавить `hypothesis` в dev-зависимости Pixi** (`pixi add --pypi hypothesis`) — требует согласия оператора
- [ ] **Написать property-based тесты для `scientific_parser`** (статусные переходы `parse_job`, инвалидные входы, валидация `user_id`)
- [ ] **Документировать инварианты системы в `ARCHITECTURE.MD`** (раздел «Инварианты системы»)
- [ ] **Добавить бенчмарки на регрессии масштабирования** (ClickHouse/PostgreSQL query latency, insert rate)
- [ ] **Формальный анализ конкурентности для Outbox / message broker** (TLA+ или систематическое перебор расписаний)

## Определение готовности (Definition of Done) для каждой задачи

- Код коммитится в репозиторий
- Проходят линтеры соответствующего стека
- Проходят тесты (если применимо)
- Документация обновлена (ARCHITECTURE.MD, QUICKSTART.md при необходимости)
- Оператор одобрил коммит