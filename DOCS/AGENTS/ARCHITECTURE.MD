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
| scientific_parser | `QNCApp/services/python/scientific_parser` | Парсинг соцсетей (VK, Telegram, YouTube, RCSB PDB, NCBI PubMed, ClinicalTrials.gov). |
| cs_nmd | `QNCApp/services/python/cs_nmd` | Молекулярный датасет: 8 сущностей cs_nmd (молекулы, конформеры, таргеты, ГЭБ, атласы мозга, фармсессии, нейровизуализация, когнитомы). |
| molecular | `QNCApp/services/python/molecular` | Фармакологическое моделирование: энтальпия (ΔH_bind), докинг лиганд-белок. |

### Взаимодействие

- **Flutter → Go API**: только HTTP/REST. Прямое подключение к Python запрещено.
- **Go API ↔ Python**: REST/HTTP (основной канал), gRPC — опционально, требует явного одобрения оператора и формализованного контракта.
  - Go API проксирует запрос на парсинг: `POST /api/v1/proxy/parse` → `POST http://localhost:8000/parse`
  - Go API проксирует CS-NMD запросы на `http://localhost:8001/api/v1/cs-nmd/*`
  - Go API проксирует молекулярное моделирование на `http://localhost:8002/api/v1/molecular/*`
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
| `go_schema` | Go Core API | `users` | `golang-migrate/migrate` |
| `py_schema` | Python-сервис | `sources`, `parse_jobs`, `posts_meta`, `schedules`, `video_transcripts`, `knowledge_base` | Alembic |
| `cs_nmd` | Python-сервис | `molecules`, `conformer_ensembles`, `target_interactions`, `pk_bbb_profiles`, `brain_parcellations`, `pharmacological_sessions`, `neuroimaging_tensors`, `cognitome_phenotypes` | Alembic |

### Правила работы со схемами

1. **Общих таблиц нет.** Каждый стек владеет только своими таблицами.
2. **Cross-schema Foreign Keys не используются.** Связь между сущностями — через `user_id` (UUID) на уровне приложения, без FK на уровне БД.
3. **Go не ссылается на таблицы Python.** FK только в одну сторону (если вообще — `py_schema` ссылается на `go_schema` логически, но без enforcing на уровне БД).
4. **Миграции раздельные.** Go мигрирует `go_schema`, Python мигрирует `py_schema`. Нет общих файлов миграций.

### ER-диаграмма (Mermaid)

```mermaid
erDiagram
    py_schema.sources ||--o{ py_schema.parse_jobs : "порождает"
    py_schema.sources ||--o{ py_schema.schedules : "содержит"
    py_schema.parse_jobs ||--o{ py_schema.posts_meta : "продуцирует"
    py_schema.posts_meta ||--o{ py_schema.video_transcripts : "содержит"
    py_schema.posts_meta ||--o{ py_schema.knowledge_base : "содержит"

    go_schema.users {
        UUID id PK
        TEXT email
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.sources {
        UUID id PK
        TEXT name
        TEXT source_type
        TEXT domain
        JSONB raw_data
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.parse_jobs {
        UUID id PK
        UUID source_id
        TEXT status CHECK (status IN ('pending','running','completed','failed','orphaned'))
        INTEGER posts_count DEFAULT 0
        TEXT error_message
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.schedules {
        UUID id PK
        UUID source_id
        TEXT cron_expr
        TEXT status DEFAULT 'pending'
        TIMESTAMPTZ created_at
        TIMESTAMPTZ published_at
        TEXT error_message
        INTEGER retry_count DEFAULT 0
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.posts_meta {
        UUID id PK
        UUID source_id
        TEXT post_id
        TEXT text
        TIMESTAMPTZ published_at
        TEXT url
        JSONB attachments
        JSONB raw_data
        TIMESTAMPTZ created_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.video_transcripts {
        UUID id PK
        UUID post_id
        TEXT language
        TEXT transcript_text
        INTEGER confidence_score
        TEXT model_used
        INTEGER processing_time_sec
        TIMESTAMPTZ created_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    py_schema.knowledge_base {
        UUID id PK
        TEXT source_type
        UUID source_id
        TEXT title
        TEXT summary_text
        JSONB key_points
        INTEGER relevance_score
        TIMESTAMPTZ created_at
        TIMESTAMPTZ archived_at
        TIMESTAMPTZ deleted_at
    }

    cs_nmd.molecules {
        UUID mol_id PK
        VARCHAR(27) inchikey UK
        TEXT canonical_smiles
        INT protonation_state_charge
        TEXT murcko_scaffold
        JSONB physicochemical_props
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    cs_nmd.conformer_ensembles {
        UUID ensemble_id PK
        UUID mol_id FK
        UUID target_id
        ENUM sampling_method
        JSONB tsallis_params
        FLOAT[] cluster_weights
        FLOAT[] cluster_energies_kcal
        TEXT zarr_uri
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    cs_nmd.target_interactions {
        UUID interaction_id PK
        UUID mol_id FK
        UUID target_id
        ENUM source_type
        FLOAT affinity_pki
        FLOAT pki_std
        FLOAT k_on_m_min
        FLOAT k_off_min
        FLOAT residence_time_tau_min
        JSONB pathway_efficacy
        TEXT fes_zarr_uri
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    cs_nmd.pk_bbb_profiles {
        UUID pk_id PK
        UUID mol_id FK
        FLOAT kp_uu_brain
        FLOAT pgp_efflux_ratio
        FLOAT plasma_protein_binding_fu
        JSONB pk_model_params
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    cs_nmd.brain_parcellations {
        VARCHAR atlas_id PK
        VARCHAR coordinate_space
        INTEGER n_regions
        TEXT receptor_density_uri
        TEXT transcriptomic_uri
        TEXT structural_connectome_uri
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    cs_nmd.pharmacological_sessions {
        UUID session_id PK
        VARCHAR subject_hash
        UUID mol_id FK
        UUID atlas_id FK
        FLOAT dose_mg
        ENUM route
        INTEGER scan_offset_min
        FLOAT estimated_brain_conc_nM
        JSONB preprocessing_pipeline
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    cs_nmd.neuroimaging_tensors {
        UUID tensor_id PK
        UUID session_id FK
        ENUM modality
        TEXT timeseries_uri
        TEXT static_fc_uri
        TEXT dynamic_fc_uri
        JSONB spectral_entropy_metrics
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }

    cs_nmd.cognitome_phenotypes {
        UUID pheno_id PK
        UUID session_id FK
        JSONB cognitive_domain_scores
        JSONB subjective_scales
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at
        TIMESTAMPTZ archived_at
    }
```

---

## 5. Инварианты системы

Ниже перечислены свойства, которые должны быть верны в любой момент времени и проверяются автоматически (включая property-based тесты через `hypothesis`):

| Инвариант | Где проверяется | Описание |
|-----------|----------------|----------|
| Статус `parse_job` ∈ {pending, running, completed, failed, orphaned} | Python (Pydantic + hypothesis) | Любой статус вне этого множества — недопустимо |
| `created_at ≤ updated_at ≤ deleted_at ≤ archived_at` | PostgreSQL + приложение | Хронологическая целостность временных меток |

Изменение инвариантов требует синхронного обновления Go-структур, Pydantic-моделей, Dart-моделей и property-based тестов (см. раздел «Синхронизация схем данных»).

---

## 7. Миграции

| Стек | Инструмент | Где хранятся | Команда применения |
|------|-----------|--------------|-------------------|
| Go | `golang-migrate/migrate` | `QNCApp/services/go/migrations/` | `migrate -path ... -database ... up` |
| Python (scientific_parser) | Alembic | `QNCApp/services/python/scientific_parser/db/migrations/versions/` | `pixi run alembic upgrade head` |
| Python (cs_nmd) | Alembic | `QNCApp/services/python/cs_nmd/db/migrations/versions/` | `pixi run alembic -c QNCApp/services/python/cs_nmd/alembic.ini upgrade head` |

Выбран `golang-migrate/migrate` для Go: чистый Go, поддержка PostgreSQL «из коробки», CLI для up/down, возможность встроить как библиотеку для авто-применения при старте.

Схема `cs_nmd` владеется Python-сервисом `cs_nmd`. Все миграции для `cs_nmd` лежат в `QNCApp/services/python/cs_nmd/db/migrations/`.

## 8. Модуль энтальпийных дескрипторов (ΔH_bind)

Расположение: `QNeuroChains/interactomics/molecular/binding/enthalpy/` (сабмодуль QNeuroChains).
Язык: Python 3.11 + RDKit, CPU-only.

Компоненты:

- `descriptors.py` — физико-химические дескрипторы (десольватация, водородные связи, MMFF94 термы: vdW, электростатика, скручивание)
- `conformer.py` — генерация 3D-конформеров (ETKDGv3, MMFF94 минимизация, кэширование по хешу SMILES)
- `scorer.py` — интеграционный энтальпийный скор (геометрическое среднее, REINVENT4-подобное преобразование)
- `cache.py` — in-memory кэширование дескрипторов и скоров по хешу SMILES
- `tests/test_enthalpy.py` — property-based тесты (Hypothesis, 9 тестов)

Статус: реализован, требует интеграции в парсинг pipeline и Go API.

## 9. CS-NMD (Cross-Scale Neuro-Molecular Dataset) — молекулярный слой

### 9.1 Обзор

Молекулярный слой CS-NMD реализует Блок А архитектуры Cross-Scale Neuro-Molecular Dataset:

| Сущность | Назначение | Хранение |
|----------|------------|----------|
| `molecules` | Реестр химических структур (канонические лиганды, дедупликация по InChIKey) | PostgreSQL схема `cs_nmd` |
| `conformer_ensembles` | Результаты GSA / REMD сэмплирования конформаций | PostgreSQL + zarr (координаты) |
| `target_interactions` | Связь лиганда с мишенью (фармакодинамика, метадинамика) | PostgreSQL + zarr (FES поверхности) |
| `pk_bbb_profiles` | Профиль проницаемости ГЭБ и экспозиция в мозге | PostgreSQL схема `cs_nmd` |
| `brain_parcellations` | Проекционные матрицы атласов (Schaefer, AHBA, коннектомы) | HDF5/Zarr URI + PostgreSQL метаданные |
| `pharmacological_sessions` | Фармакологические сессии (доза, путь введения, субъект) | PostgreSQL схема `cs_nmd` |
| `neuroimaging_tensors` | fMRI/EEG/MEG/PET временные ряды и матрицы FC | Zarr (BIDS Derivatives) + PostgreSQL метаданные |
| `cognitome_phenotypes` | Когнитивные и феноменологические метрики | PostgreSQL схема `cs_nmd` |

### 9.2 API эндпоинты

Все эндпоинты доступны через Go Core API (прокси к Python/ML-воркеру на порт 8001) и напрямую через Python FastAPI на порту 8001:

| Метод | Путь | Описание |
|-------|------|----------|
| `POST` | `/api/v1/cs-nmd/molecules` | Создать молекулу |
| `GET` | `/api/v1/cs-nmd/molecules/{mol_id}` | Получить молекулу по ID |
| `GET` | `/api/v1/cs-nmd/molecules` | Список молекул с пагинацией |
| `POST` | `/api/v1/cs-nmd/conformer-ensembles` | Создать ансамбль конформаций |
| `GET` | `/api/v1/cs-nmd/conformer-ensembles/{ensemble_id}` | Получить ансамбль по ID |
| `GET` | `/api/v1/cs-nmd/conformer-ensembles` | Список ансамблей с пагинацией |
| `POST` | `/api/v1/cs-nmd/target-interactions` | Создать взаимодействие лиганд-мишень |
| `GET` | `/api/v1/cs-nmd/target-interactions/{interaction_id}` | Получить взаимодействие по ID |
| `GET` | `/api/v1/cs-nmd/target-interactions` | Список взаимодействий с пагинацией |
| `POST` | `/api/v1/cs-nmd/pk-bbb-profiles` | Создать профиль ГЭБ |
| `GET` | `/api/v1/cs-nmd/pk-bbb-profiles/{pk_id}` | Получить профиль ГЭБ по ID |
| `GET` | `/api/v1/cs-nmd/pk-bbb-profiles` | Список профилей ГЭБ с пагинацией |
| `POST` | `/api/v1/cs-nmd/brain-parcellations` | Создать атлас мозга |
| `GET` | `/api/v1/cs-nmd/brain-parcellations/{atlas_id}` | Получить атлас по ID |
| `GET` | `/api/v1/cs-nmd/brain-parcellations` | Список атласов |
| `POST` | `/api/v1/cs-nmd/pharmacological-sessions` | Создать фармакологическую сессию |
| `GET` | `/api/v1/cs-nmd/pharmacological-sessions/{session_id}` | Получить сессию по ID |
| `GET` | `/api/v1/cs-nmd/pharmacological-sessions` | Список сессий |
| `POST` | `/api/v1/cs-nmd/neuroimaging-tensors` | Создать нейровизуализационный тензор |
| `GET` | `/api/v1/cs-nmd/neuroimaging-tensors/{tensor_id}` | Получить тензор по ID |
| `GET` | `/api/v1/cs-nmd/neuroimaging-tensors` | Список тензоров |
| `POST` | `/api/v1/cs-nmd/cognitome-phenotypes` | Создать когнитомный фенотип |
| `GET` | `/api/v1/cs-nmd/cognitome-phenotypes/{pheno_id}` | Получить фенотип по ID |
| `GET` | `/api/v1/cs-nmd/cognitome-phenotypes` | Список фенотипов |

### 9.3 Правила работы со схемой `cs_nmd`

1. Схема `cs_nmd` владеет Python-сервисом `cs_nmd` (Alembic миграции).
2. Cross-schema Foreign Keys не используются (связи через mol_id на уровне приложения).
3. Go API не создает таблицы в `cs_nmd` напрямую — только читает/пишет через свои эндпоинты, проксируя в Python при необходимости.
4. Все таблицы содержат мягкое удаление: `created_at`, `updated_at`, `deleted_at`, `archived_at`.
5. InChIKey — уникальный ключ дедупликации (27 символов, индекс).
6. Zarr URIs хранятся как текстовые ссылки на массивы в S3-совместимом хранилище (MinIO).
