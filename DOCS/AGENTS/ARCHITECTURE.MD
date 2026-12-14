# QNC — Архитектура системы (ARCHITECTURE.MD)

Документ описывает архитектуру прикладной части QNC (`QNCApp`), границы между сервисами, схему базы данных и правила взаимодействия компонентов.

## 1. Обзор системы

QNCApp состоит из трёх уровней:

```
Flutter-клиент (QNCApp/apps/client)
        │ HTTP/REST
        ▼
Go Core API (QNCApp/services/go) ───▶ Python/ML-воркеры (REST/gRPC)
        │
        ▼
    ClickHouse / PostgreSQL / YTsaurus
```

### Границы ответственности

| Уровень | Путь | Ответственность |
| ------- | ---- | --------------- |
| Клиент | `QNCApp/apps/client` | UI, только через Go API. Прямой доступ к Python запрещён. |
| Core API | `QNCApp/services/go` | Роутинг, аутентификация, сессии, прокси к Python/ClickHouse. |
| Python/ML | `QNCApp/services/python/scientific_parser` | Парсинг VK, автопланирование, диспатч, интеграция с ClearML. |

### Взаимодействие

- **Flutter → Go API**: только HTTP/REST. Прямое подключение к Python запрещено.
- **Go API ↔ Python**: REST/HTTP (основной канал), gRPC — опционально, требует явного одобрения оператора и формализованного контракта.
  - Go API проксирует запрос на парсинг: `POST /api/v1/proxy/parse` → `POST http://python:8000/parse`
- **Go API → ClickHouse**: нативный клиент.
- **Python → ClickHouse**: нативный драйвер.
- Версионирование API: `/api/v1`, при breaking change — `/api/v2`.

---

## 2. Архитектура базы данных (PostgreSQL)

### Разделение по схемам

Таблицы разделены по схемам для независимости стеков:

| Схема | Владелец | Таблицы | Инструмент миграций |
| ----- | -------- | ------- | ------------------- |
| `go_schema` | Go Core API | `users`, `sessions`, `api_keys`, `configs` | `golang-migrate/migrate` |
| `py_schema` | Python-сервис | `parse_jobs`, `schedules`, `sources`, `posts_meta` | Alembic |

### Правила работы со схемами

1. **Общих таблиц нет.** Каждый стек владеет только своими таблицами.
2. **Cross-schema Foreign Keys не используются.** Связь между сущностями — через `user_id` (UUID) на уровне приложения, без FK на уровне БД.
3. **Go не ссылается на таблицы Python.** FK только в одну сторону (если вообще — `py_schema` ссылается на `go_schema` логически, но без enforcing на уровне БД).
4. **Миграции раздельные.** Go мигрирует `go_schema`, Python мигрирует `py_schema`. Нет общих файлов миграций.

---

## 3. Мягкое удаление (Soft Delete)

- Все таблицы пользователей в `go_schema` имеют колонку `deleted_at TIMESTAMPTZ`.
- Жёсткого удаления (`DELETE`) нет — только помечание `deleted_at`.
- Python-сервис не удаляет записи из `go_schema.users`, только помечает связанные `py_schema.parse_jobs` как `orphaned` при `deleted_at` пользователя.

---

## 4. Обработка общих сущностей (application-level references)

Общие сущности (пользователи, сессии) принадлежат Go. Python ссылается на них через `user_id` без FK на уровне БД.

| Сценарий | Решение |
| -------- | ------- |
| Python создаёт `parse_job` с `user_id` | Вызов `GET /api/v1/users/{user_id}` в Go API перед вставкой. Если 404 — отвергает запрос. |
| Удаление пользователя с активными задачами | `409 Conflict` если есть активные задачи; или cascade через Python API `DELETE /parse-jobs?user_id={id}`. |
| Go показывает задачи пользователя в админке | `GET /parse-jobs?user_id={id}` через Python API. |
| Нужен JOIN пользователя и задач | Агрегация на стороне Go через два API-вызова, не SQL JOIN. |
| Изменение `user_id` в `parse_job` | Валидация через `GET /api/v1/users/{new_user_id}` в Go API перед обновлением. |

### Пример DDL

```sql
-- go_schema (владелец: Go)
CREATE SCHEMA go_schema;

CREATE TABLE go_schema.users (
    id UUID PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ
);

-- py_schema (владелец: Python)
CREATE SCHEMA py_schema;

CREATE TABLE py_schema.parse_jobs (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,   -- нет FK, валидация через Go API
    source_id TEXT NOT NULL,
    status TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 5. Инварианты системы

Ниже перечислены свойства, которые должны быть верны в любой момент времени и проверяются автоматически (включая property-based тесты через `hypothesis`):

| Инвариант | Где проверяется | Описание |
|-----------|----------------|----------|
| Статус `parse_job` ∈ {new, running, completed, failed, orphaned} | Python (Pydantic + hypothesis) | Любой статус вне этого множества — недопустимо |
| `user_id` в `py_schema.parse_jobs` валиден через `GET /api/v1/users/{user_id}` | Go API → Python | Нет задач без существующего пользователя |
| При `deleted_at` пользователя в `go_schema.users` все его `parse_jobs` помечены `orphaned` | Python | Нет активных задач у удалённого пользователя |
| `created_at` ≤ `updated_at` (если заполнено) | Go / Python | Хронологическая целостность сущностей |

Изменение инвариантов требует синхронного обновления Go-структур, Pydantic-моделей, Dart-моделей и property-based тестов (см. раздел «Синхронизация схем данных»).

---

## 6. Outbox pattern (для будущей асинхронности)

Таблица `go_schema.outbox` для событий (тип `user.deleted`, `parse_job.completed` и т.д.):

- Python читает outbox через polling или `LISTEN/NOTIFY` PostgreSQL.
- Позволяет перейти на полноценный message broker (Redis/RabbitMQ) без изменения логики приложений.
- Пока не реализовано — достаточно прямых API-вызовов между сервисами.

---

## 6. Миграции

(Примечание: нумерация разделов сдвинута на единицу после вставки раздела «Инварианты системы».)

| Стек | Инструмент | Где хранятся | Команда применения |
|------|-----------|--------------|-------------------|
| Go | `golang-migrate/migrate` | `QNCApp/services/go/migrations/` | `migrate -path ... -database ... up` |
| Python | Alembic | `QNCApp/services/python/scientific_parser/migrations/` | `pixi run alembic upgrade head` |

Выбран `golang-migrate/migrate` для Go: чистый Go, поддержка PostgreSQL «из коробки», CLI для up/down, возможность встроить как библиотеку для авто-применения при старте.

---

## 7. Безопасность

- Все эндпоинты Go API требуют аутентификации (кроме публично объявленных оператором).
- RBAC: роли врач, пациент, админ, исследователь без дублирования правил в нескольких источниках.
- JWT-токены не хранятся в локальном хранилище клиента без шифрования; срок жизни ограничен.
- Запрет на IDOR, Broken Access Control, Mass Assignment.
- PHI/PII не логируются в открытом виде.
- Consent-based access: доступ к данным только при согласии пользователя/пациента.
- Аудит действий: кто, когда, что делал с данными пациента.

---

## 8. Развёртывание

- Локальная разработка — только CPU (AMD Ryzen 5 5500U). Нет CUDA/DirectML в дефолтном окружении.
- Python через Pixi, Go через системный компилятор, Flutter через FVM.
- Docker-инфраструктура — запланирована, но ещё не реализована.