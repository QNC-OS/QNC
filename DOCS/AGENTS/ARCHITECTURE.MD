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

## 2. Стандарт временных меток (все кастомные сущности)

Все таблицы в `py_schema` и новые таблицы в `go_schema` содержат четыре обязательные временные метки:

| Поле | Тип | Назначение |
|------|-----|------------|
| `created_at` | `TIMESTAMPTZ` | Время создания записи (`DEFAULT NOW()`) |
| `updated_at` | `TIMESTAMPTZ` | Время последнего изменения (обновляется при `UPDATE`) |
| `deleted_at` | `TIMESTAMPTZ` | Мягкое удаление (`NULL` = активна) |
| `archived_at` | `TIMESTAMPTZ` | Архивация (`NULL` = не архивирована, доступна только для чтения/аудита) |

**Инварианты:**
- `created_at ≤ updated_at`
- `updated_at ≤ deleted_at` (если `deleted_at` заполнено)
- `deleted_at ≤ archived_at` (если `archived_at` заполнено)
- При `deleted_at IS NOT NULL` запись исключается из обычных запросов (требуется явный флаг `include_deleted`)
- При `archived_at IS NOT NULL` запись доступна только для чтения/аудита

---

## 3. Архитектура базы данных (PostgreSQL)

### Разделение по схемам

Таблицы разделены по схемам для независимости стеков:

| Схема | Владелец | Таблицы | Инструмент миграций |
| ----- | -------- | ------- | ------------------- |
| `go_schema` | Go Core API | `users`, `sessions`, `api_keys`, `configs`, `outbox` | `golang-migrate/migrate` |
| `py_schema` | Python-сервис | `platforms`, `sources`, `parse_jobs`, `posts_meta`, `media_assets`, `schedules` | Alembic |

### Правила работы со схемами

1. **Общих таблиц нет.** Каждый стек владеет только своими таблицами.
2. **Cross-schema Foreign Keys не используются.** Связь между сущностями — через `user_id` (UUID) на уровне приложения, без FK на уровне БД.
3. **Go не ссылается на таблицы Python.** FK только в одну сторону (если вообще — `py_schema` ссылается на `go_schema` логически, но без enforcing на уровне БД).
4. **Миграции раздельные.** Go мигрирует `go_schema`, Python мигрирует `py_schema`. Нет общих файлов миграций.

### ER-диаграмма (Mermaid)

```mermaid
erDiagram
    go_schema.users ||--o{ py_schema.sources : "владелец"
    go_schema.users ||--o{ py_schema.parse_jobs : "владелец"
    py_schema.platforms ||--o{ py_schema.sources : "размещает"
    py_schema.sources ||--o{ py_schema.parse_jobs : "порождает"
    py_schema.parse_jobs ||--o{ py_schema.posts_meta : "продуцирует"
    py_schema.sources ||--o{ py_schema.posts_meta : "содержит"
    py_schema.posts_meta ||--o{ py_schema.media_assets : "содержит"

    go_schema.users {
        UUID id PK
        TEXT email
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.platforms {
        SMALLINT id PK
        TEXT name UK CHECK (name IN ('vk','telegram','youtube'))
        TEXT api_version
        JSONB config
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.sources {
        UUID id PK
        UUID user_id
        SMALLINT platform_id
        TEXT source_id
        TEXT source_name
        JSONB raw_source_info
        BOOLEAN is_public
        TIMESTAMPTZ last_parsed_at
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.parse_jobs {
        UUID id PK
        UUID user_id
        UUID source_id
        SMALLINT platform_id
        TEXT status CHECK (status IN ('new','running','completed','failed','orphaned'))
        INTEGER posts_count DEFAULT 0
        TEXT error_message
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.posts_meta {
        UUID id PK
        UUID job_id
        UUID source_id
        TEXT platform
        TEXT external_post_id
        TEXT author_external_id
        TEXT signer_id
        TEXT text
        TIMESTAMPTZ published_at
        TEXT url
        INTEGER likes_count DEFAULT 0
        INTEGER views_count DEFAULT 0
        INTEGER reposts_count DEFAULT 0
        INTEGER comments_count DEFAULT 0
        JSONB attachments
        JSONB copy_history
        JSONB geo
        BOOLEAN is_pinned DEFAULT FALSE
        BOOLEAN is_ad DEFAULT FALSE
        TEXT post_type
        JSONB fwd_from
        JSONB admins
        JSONB contacts
        JSONB recording_location
        JSONB raw_data
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.media_assets {
        UUID id PK
        UUID post_id
        TEXT media_type
        TEXT mime_type
        BIGINT size_bytes
        TEXT sha3_512_hash
        TEXT storage_url
        TEXT storage_provider
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }
```

---

## 4. Мягкое удаление, архивация и обработка общих сущностей

### Мягкое удаление и архивация (Soft Delete + Archive)

- Все таблицы в `py_schema` и новые таблицы в `go_schema` имеют колонки `deleted_at TIMESTAMPTZ` и `archived_at TIMESTAMPTZ`.
- Жёсткого удаления (`DELETE`) нет — только помечание `deleted_at`.
- Python-сервис не удаляет записи из `go_schema.users`, только помечает связанные `py_schema.parse_jobs` как `orphaned` при `deleted_at` пользователя.
- При `archived_at IS NOT NULL` запись доступна только для чтения/аудита, не для модификации.

### Обработка общих сущностей (application-level references)

Общие сущности (пользователи, сессии) принадлежат Go. Python ссылается на них через `user_id` без FK на уровне БД.

| Сценарий | Решение |
| -------- | ------- |
| Python создаёт `parse_job` с `user_id` | Вызов `GET /api/v1/users/{user_id}` в Go API перед вставкой. Если 404 — отвергает запрос. |
| Удаление пользователя с активными задачами | `409 Conflict` если есть активные задачи; или cascade через Python API `DELETE /parse-jobs?user_id={id}`. |
| Go показывает задачи пользователя в админке | `GET /parse-jobs?user_id={id}` через Python API. |
| Нужен JOIN пользователя и задач | Агрегация на стороне Go через два API-вызова, не SQL JOIN. |
| Изменение `user_id` в `parse_job` | Валидация через `GET /api/v1/users/{new_user_id}` в Go API перед обновлением. |

### Пример DDL (go_schema)

```sql
-- go_schema (владелец: Go)
CREATE SCHEMA go_schema;

CREATE TABLE go_schema.users (
    id UUID PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,
    archived_at TIMESTAMPTZ
);

CREATE TABLE go_schema.outbox (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type TEXT NOT NULL,
    aggregate_id UUID NOT NULL,
    event_type TEXT NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    processed_at TIMESTAMPTZ,
    processing_attempts INTEGER DEFAULT 0,
    status TEXT DEFAULT 'pending' CHECK (status IN ('pending','processing','completed','failed')),
    UNIQUE (aggregate_type, aggregate_id, event_type)
);
```

### Пример DDL (py_schema)

```sql
-- py_schema (владелец: Python)
CREATE SCHEMA py_schema;

CREATE TABLE py_schema.platforms (
    id SMALLSERIAL PRIMARY KEY,
    name TEXT UNIQUE NOT NULL CHECK (name IN ('vk','telegram','youtube')),
    api_version TEXT NOT NULL,
    config JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,
    archived_at TIMESTAMPTZ
);

CREATE TABLE py_schema.sources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    platform_id SMALLINT NOT NULL REFERENCES py_schema.platforms(id),
    source_id TEXT NOT NULL,
    source_name TEXT,
    raw_source_info JSONB DEFAULT '{}',
    is_public BOOLEAN DEFAULT TRUE,
    last_parsed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,
    archived_at TIMESTAMPTZ,
    UNIQUE (platform_id, source_id)
);

CREATE TABLE py_schema.parse_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    source_id UUID NOT NULL REFERENCES py_schema.sources(id),
    platform_id SMALLINT NOT NULL REFERENCES py_schema.platforms(id),
    status TEXT NOT NULL CHECK (status IN ('new','running','completed','failed','orphaned')),
    posts_count INTEGER DEFAULT 0,
    error_message TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,
    archived_at TIMESTAMPTZ
);

CREATE TABLE py_schema.posts_meta (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id UUID NOT NULL REFERENCES py_schema.parse_jobs(id),
    source_id UUID NOT NULL REFERENCES py_schema.sources(id),
    platform TEXT NOT NULL,
    external_post_id TEXT NOT NULL,
    author_external_id TEXT,
    signer_id TEXT,
    text TEXT NOT NULL,
    published_at TIMESTAMPTZ NOT NULL,
    url TEXT NOT NULL,
    likes_count INTEGER DEFAULT 0,
    views_count INTEGER DEFAULT 0,
    reposts_count INTEGER DEFAULT 0,
    comments_count INTEGER DEFAULT 0,
    attachments JSONB DEFAULT '[]',
    copy_history JSONB,
    geo JSONB,
    is_pinned BOOLEAN DEFAULT FALSE,
    is_ad BOOLEAN DEFAULT FALSE,
    post_type TEXT,
    fwd_from JSONB,
    admins JSONB,
    contacts JSONB,
    recording_location JSONB,
    raw_data JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,
    archived_at TIMESTAMPTZ,
    UNIQUE (source_id, external_post_id)
);

CREATE TABLE py_schema.media_assets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id UUID NOT NULL REFERENCES py_schema.posts_meta(id),
    media_type TEXT NOT NULL,
    mime_type TEXT NOT NULL,
    size_bytes BIGINT NOT NULL,
    sha3_512_hash TEXT NOT NULL,
    storage_url TEXT NOT NULL,
    storage_provider TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ,
    archived_at TIMESTAMPTZ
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
| `created_at ≤ updated_at ≤ deleted_at ≤ archived_at` | PostgreSQL + приложение | Хронологическая целостность временных меток |
| Пара `(platform_id, source_id)` уникальна в `py_schema.sources` | PostgreSQL | Нет дублей источников в рамках платформы |
| Пара `(source_id, external_post_id)` уникальна в `py_schema.posts_meta` | PostgreSQL | Нет дублей постов в рамках источника |
| `sha3_512_hash` в `py_schema.media_assets` используется для дедупликации | Python | Один и тот же медиа-файл хранится один раз |

Изменение инвариантов требует синхронного обновления Go-структур, Pydantic-моделей, Dart-моделей и property-based тестов (см. раздел «Синхронизация схем данных»).

---

## 6. Outbox pattern (для будущей асинхронности)

Таблица `go_schema.outbox` для событий (тип `user.deleted`, `parse_job.completed`, `source.deleted` и т.д.):

- Python пишет в outbox при смене статуса `parse_job` (через Go API или directement).
- Python читает outbox через polling или `LISTEN/NOTIFY` PostgreSQL.
- Позволяет перейти на полноценный message broker (Redis/RabbitMQ) без изменения логики приложений.
- Пока не реализовано — достаточно прямых API-вызовов между сервисами.

### Диаграмма информационных потоков (безопасность)

```mermaid
flowchart TB
    subgraph External["Внешние API"]
        VK[VK API]
        TG[Telegram API]
        YT[YouTube API]
    end

    subgraph Parser["FastAPI Парсер"]
        VKP[VK Parser]
        TGP[Telegram Parser]
        YTP[YouTube Parser]
        MASK[Контроль PII / Аудит доступа]
    end

    subgraph DB["PostgreSQL py_schema"]
        PUB[[Публичные поля:<br/>text, url, likes, views,<br/>published_at, platform]]
        PII[[Чувствительные поля:<br/>from_id, signer_id, contacts,<br/>admins, geo, fwd_from,<br/>copy_history, recording_location]]
        RAW[[raw_data (хранится по решению оператора)]]
    end

    subgraph Storage["Объектное хранилище"]
        MEDIA[Медиа-объекты:<br/>видео, изображения, 3D,<br/>fMRI NIfTI/DICOM, markdown]
    end

    VK --> VKP
    TG --> TGP
    YT --> YTP
    VKP --> MASK
    TGP --> MASK
    YTP --> MASK
    MASK --> PUB
    MASK --> PII
    MASK --> RAW
    PUB --> DB
    PII --> DB
    RAW --> DB
    MASK --> S3
    S3 --> MEDIA
    
    style PII fill:#ffcccc,stroke:#ff0000,stroke-width:2px
    style RAW fill:#fff4cc,stroke:#ffaa00,stroke-width:2px
    style PUB fill:#ccffcc,stroke:#00aa00,stroke-width:2px
```

---

## 7. Миграции

| Стек | Инструмент | Где хранятся | Команда применения |
|------|-----------|--------------|-------------------|
| Go | `golang-migrate/migrate` | `QNCApp/services/go/migrations/` | `migrate -path ... -database ... up` |
| Python | Alembic | `QNCApp/services/python/scientific_parser/migrations/` | `pixi run alembic upgrade head` |

Выбран `golang-migrate/migrate` для Go: чистый Go, поддержка PostgreSQL «из коробки», CLI для up/down, возможность встроить как библиотеку для авто-применения при старте.

---

## 8. Медиа-хранилище (отдельно от PostgreSQL)

Медиафайлы (видео, изображения, маркдауны, 3D-файлы, данные нейровизуализации) **не хранятся в PostgreSQL** как `BYTEA`. Хранятся в объектном хранилище, в БД — только ссылки и метаданные.

### Поддерживаемые медиа-типы

| Категория | Форматы | Применение в проекте |
|-----------|---------|----------------------|
| Изображения | JPG, PNG, WEBP, GIF | Вложения VK/Telegram, обложки YouTube |
| Видео | MP4, MOV, AVI, WebM | Видео YouTube, видеозаписи VK |
| Документы | PDF, DOCX, TXT, MD | Прикреплённые файлы, маркдауны с описанием исследований |
| 3D-облака точек | PLY, OBJ, PCD, LAS | Нейровизуализация, 3D-модели мозга/структур |
| fMRI / нейровизуализация | NIfTI (.nii, .nii.gz), DICOM, NRRD | Данные функциональной томографии, карты активации |

### Таблица `media_assets`

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | `UUID` | PK |
| `post_id` | `UUID` | FK на `posts_meta.id` |
| `media_type` | `TEXT` | `image` / `video` / `document` / `markdown` / `point_cloud_3d` / `fmri_nifti` / `fmri_dicom` / `neuro_visualization` |
| `mime_type` | `TEXT` | MIME-тип файла |
| `size_bytes` | `BIGINT` | Размер в байтах |
| `sha3_512_hash` | `TEXT` | Контрольная сумма SHA3-512 для дедупликации |
| `storage_url` | `TEXT` | Ссылка в объектном хранилище (MinIO/S3/path) |
| `storage_provider` | `TEXT` | `minio` / `s3` / `local_fs` |
| `created_at` | `TIMESTAMPTZ` | Время загрузки |

---

## 9. Криптографический стек

| Назначение | Алгоритм | Стандарт | Обоснование |
|------------|----------|----------|-------------|
| Хеширование медиа/контрольных сумм | **SHA3-512** | NIST FIPS 202 | Квантовая стойкость прообраза ≈ 256 бит после Гровера, устойчива к атаке длины |
| Ключевое обмен (сеансовый ключ) | **X25519 + ML-KEM-768** | RFC 7748 + NIST FIPS 203 | Гибрид классики + постквантовая защита от harvest-now-decrypt-later |
| Цифровая подпись (подпись постов, аудит) | **Ed25519 + ML-DSA** | RFC 8032 + NIST FIPS 204 | Гибрид: Ed25519 устойчива к повторному nonce, ML-DSA защита от квантовых атак |
| Шифрование данных на диске (PHI/PII) | **AES-256-GCM** | NIST FIPS 197 | Симметричное шифрование, ключ защищён гибридным KEM |

**Критическое замечание:** ECDSA (без ML-DSA) ломается алгоритмом Шора на квантовом компьютере. Гибрид Ed25519+ML-DSA обеспечивает оборонную глубину: для подделки подписи нужно сломать Обе схемы.

**Управление ключами:** приватные ключи хранятся зашифрованными на уровне приложения, ротация каждые N месяцев, каждая операция с ключом логируется (аудит).

---

## 10. Стратегия асинхронности и коммуникаций

| Компонент | Технология | Статус | Обоснование |
|-----------|------------|--------|-------------|
| REST/HTTP между Flutter → Go API | HTTP/REST | ✅ Реализовано | Основной канал клиента |
| REST/gRPC между Go API ↔ Python | REST/HTTP | ✅ Реализовано | gRPC требует явного одобрения оператора |
| Outbox pattern (`go_schema.outbox`) | PostgreSQL LISTEN/NOTIFY | 📋 Планируется (Этап 4) | Разделение API от выполнения задач |
| Message broker (Redis/RabbitMQ) | Redis / RabbitMQ | 📋 Планируется (Этап 4) | Очереди задач парсинга, изоляция rate limits по платформам |
| WebSocket / gRPC-stream | — | ❌ Запрещено без одобрения | Требует явного согласия оператора (см. AGENTS.MD) |

**Рекомендуемая стратегия:**
1. Фаза 1 (текущая): REST + PostgreSQL OUTBOX.
2. Фаза 2 (Этап 4): Message Broker (Redis/RabbitMQ) для очередей парсинга.
3. Фаза 3 (опционально): WebSocket только после отдельного одобрения оператора для real-time уведомлений о статусе `parse_job`.

---

## 11. Безопасность

- Все эндпоинты Go API требуют аутентификации (кроме публично объявленных оператором).
- RBAC: роли врач, пациент, админ, исследователь без дублирования правил в нескольких источниках.
- JWT-токены не хранятся в локальном хранилище клиента без шифрования; срок жизни ограничен.
- Запрет на IDOR, Broken Access Control, Mass Assignment.
- PHI/PII не логируются в открытом виде.
- Consent-based access: доступ к данным только при согласии пользователя/пациента.
- Аудит действий: кто, когда, что делал с данными пациента.
- **Исключение для парсеров соцсетей:** поля `from_id`, `signer_id`, `contacts`, `admins`, `geo`, `fwd_from`, `copy_history`, `recordingDetails.location` хранятся без PII-маскирования по явному решению оператора. Фиксировано в `SECURITY.MD` с компенсационными мерами (шифрование при хранении, аудит чтения, разделение ролей).

---

## 13. Развёртывание

- Локальная разработка — только CPU (AMD Ryzen 5 5500U). Нет CUDA/DirectML в дефолтном окружении.
- Python через Pixi, Go через системный компилятор, Flutter через FVM.
- Docker-инфраструктура — запланирована, но ещё не реализована.
- Для локальной разработки парсеров соцсетей требуется: PostgreSQL, ClickHouse, MinIO (S3-совместимое хранилище для медиа).