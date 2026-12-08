# QNC — Список задач (TASKS.MD)

Атомарные задачи для реализации архитектуры. Статус: [ ] не начато / [x] выполнено.

## 1. Документация (Приоритет High)

- [ ] **Создать DOCS/AGENTS/QUICKSTART.md** — инструкция по запуску с нуля (сделано)
- [ ] **Создать DOCS/AGENTS/ARCHITECTURE.MD** — спецификация интерфейсов сервисов, схема БД (в процессе)
- [ ] **Создать DOCS/AGENTS/TASKS.MD** — этот файл (в процессе)
- [ ] **Создать DOCS/AGENTS/DEV_ROADMAP.MD** — стратегический план развития
- [ ] **Обновить .clinerules/TECH_STACK.md** — добавить раздел с путями к технической документации

## 2. Go Core API (Приоритет High)

- [ ] **Реализовать базовый Go Core API с эндпоинтом `GET /health`** — `main.go`目前是 заглушка
- [ ] **Добавить эндпоинт `GET /api/v1/users/{id}`** — для валидации пользователей из Python
- [ ] **Добавить эндпоинт `GET /api/v1/users`** — список пользователей
- [ ] **Подключить Bun ORM + golang-migrate/migrate** — для `go_schema` (users, sessions, api_keys, configs)
- [ ] **Реализовать мягкое удаление пользователей (`deleted_at`)**
- [ ] **go build ./... и go vet ./... проходят без ошибок**

## 3. Python-сервис (Приоритет High)

- [ ] **Добавить Pixi-таск для запуска Python-сервера** (`pixi run start-parser` или аналогично)
- [ ] **Исправить планировщик: подключить `_publish_callback`** — сейчас задачи только логируют предупреждение
- [ ] **Подключить SQLAlchemy 2.0 + Alembic** — для `py_schema` (parse_jobs, schedules, sources, posts_meta)
- [ ] **Добавить валидацию `user_id` через Go API** перед созданием `parse_job`
- [ ] **pixi run pytest проходит без ошибок**

## 4. Flutter-клиент (Приоритет Medium)

- [x] **Добавить базовый HTTP-клиент** для общения с Go API (`lib/services/api_service.dart`)
- [x] **Реализовать `GET /health` через Go API** из Flutter (`HealthCheckPage`)
- [x] **fvm dart analyze проходит без ошибок**

## 5. Интеграция Go ↔ Python (Приоритет High)

- [x] **Реализовать прокси в Go API** — перенаправление запросов на Python-сервис (`POST /api/v1/proxy/parse`)
- [ ] **Интеграционный тест** — сквозной запрос через оба сервиса
- [x] **Обновить ARCHITECTURE.MD** с описанием контракта

## 6. Инфраструктура (Приоритет Medium)

- [ ] **Аудит подмодулей** — проверить `git submodule status`, вложенные подмодули (QNChainRL, clinicalcompass2026_Resonance)
- [ ] **Docker-инфраструктура** — `docker-compose.yaml` для PostgreSQL, ClickHouse, Redis
- [ ] **Очистка репозитория** — удалить `__pycache__`, `.pytest_cache`, build-артефакты

## 7. Линтинг и безопасность (Приоритет Medium)

- [ ] **pixi run ruff check .** — проходит
- [ ] **pixi run ruff format --check** — проходит
- [ ] **govulncheck ./...** в Go (если установлен)
- [ ] **fvm dart analyze** в Flutter — проходит

## Определение готовности (Definition of Done) для каждой задачи

- Код коммитится в репозиторий
- Проходят линтеры соответствующего стека
- Проходят тесты (если применимо)
- Документация обновлена (ARCHITECTURE.MD, QUICKSTART.md при необходимости)
- Оператор одобрил коммит
