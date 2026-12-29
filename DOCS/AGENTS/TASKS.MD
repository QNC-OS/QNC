# QNC — Список задач (TASKS.MD)

Атомарные задачи для реализации архитектуры. Статус: [x] выполнено / [ ] не начато.

Заметка: выполненные задачи перенесены в `DOCS/Archive/TASKS_COMPLETED.md`. Актуальный файл содержит только невыполненное.

## 0. Молекулярный слой CS-NMD — Этап 1 (Приоритет High) — ВЫПОЛНЕНО

- [x] **ORM-модели CS-NMD** — `Molecule`, `ConformerEnsemble`, `TargetInteraction` в схеме `cs_nmd` (`db/models_cs_nmd.py`)
- [x] **Alembic миграция cs_nmd** — `007_create_cs_nmd_tables.py` (схема `cs_nmd`, 3 таблицы, FK, JSONB, массивы Float)
- [x] **Pydantic DTO CS-NMD** — `MoleculeCreate/Response`, `ConformerEnsembleCreate/Response`, `TargetInteractionCreate/Response` в `models.py`
- [x] **FastAPI эндпоинты CS-NMD** — `POST/GET /api/v1/cs-nmd/molecules`, `POST/GET /api/v1/cs-nmd/conformer-ensembles`, `POST/GET /api/v1/cs-nmd/target-interactions` в `main.py`
- [x] **Go API типы CS-NMD** — `Molecule`, `ConformerEnsemble`, `TargetInteraction` struct + DTO в `main.go`
- [x] **Go API эндпоинты CS-NMD** — `createMoleculeHandler`, `getMoleculeHandler`, `createConformerEnsembleHandler`, `createTargetInteractionHandler` + роуты
- [x] **Dart-модели CS-NMD** — `lib/models/cs_nmd.dart` с ручной сериализацией (без новых зависимостей)
- [x] **Линтеры** — `ruff check`, `ruff format`, `go vet`, `go build`, `fvm dart analyze` — пройдены

## 1. Парсеры соцсетей (VK, Telegram, YouTube) (Приоритет High)

- [x] **VK парсер** — реализован (`vk_parser.py`), поддерживает поля `copy_history`, `geo`, `signer_id`, `from_id`, `contacts`, `fwd_from`
- [x] **Telegram коннектор** — `TelegramParser(BaseParser)` через Telethon реализован (`telegram_parser.py`), требует `TELEGRAM_API_ID`, `TELEGRAM_API_HASH`, `TELEGRAM_PHONE`
- [x] **YouTube коннектор** — `YouTubeParser` через yt-dlp реализован (`youtube_parser.py`), извлекает метаданные без скачивания
- [x] **Фабрика коннекторов** — `ParserFactory` в `factory.py`, регистрация всех парсеров в `main.py`
- [x] **Эндпоинт /parse** — принимает `platform` + `source_id` + `count`, роутит к нужному парсеру
- [ ] **Аудит безопасности VK-парсера** — проверка `raw_data`, логирование токена, rate limiting, обработка ошибок
- [ ] **Объектное хранилище (S3-compatible)** — таблица `media_assets`, загрузка/дедупликация по `sha3_512_hash`. MinIO не требуется проекту — объектное хранилище отложено до явной необходимости.

## 2. Безопасность и криптография (Приоритет High)

- [ ] **Криптографический стек** — SHA3-512, ML-KEM-768, Ed25519+ML-DSA, AES-256-GCM (фиксировано в ARCHITECTURE.MD, требует согласия оператора)
- [ ] **Управление ключами** — хранение приватных ключей зашифрованными, ротация, аудит операций с ключами
- [ ] **Outbox pattern** — таблица `go_schema.outbox`, генерация событий при смене статуса `parse_job`
- [ ] **Message Broker** — Redis/RabbitMQ на Этапе 4 (требует согласия оператора по правилам docker-compose)
- [ ] **WebSocket** — только после отдельного одобрения оператора (AGENTS.MD запрещает без согласия)
- [ ] **Соответствие 152-ФЗ / GDPR / HIPAA** — оценка юристом / ДПО до внедрения в продакшене

## 3. Верификация и инварианты (Приоритет High)

- [ ] **Добавить бенчмарки на регрессии масштабирования** (ClickHouse/PostgreSQL query latency, insert rate)
- [ ] **Формальный анализ конкурентности для Outbox / message broker** (TLA+ или систематическое перебор расписаний)

## 4. Интеграция модуля энтальпии (Приоритет High)

- [ ] **Аудит существующего кода энтальпии** — `QNeuroChains/interactomics/molecular/binding/enthalpy/` (9 тестов, Python + RDKit, CPU-only)
- [ ] **Интеграция энтальпийного скора в парсинг pipeline** — `QNCApp/services/python/scientific_parser/pipeline.py`
- [x] **API эндпоинт энтальпии в Go API** — `POST /api/v1/enthalpy/score` в `QNCApp/services/go/main.go`

## 5. Докинг и биомолекулярное взаимодействие (Приоритет Medium)

- [ ] **Определить место докинг-модуля** — QNeuroChains vs QNCApp/services/modules
- [ ] **Реализовать базовый докинг** (лиганд-белок) — `QNeuroChains/interactomics/`
- [ ] **Добавить API эндпоинт докинга** — `POST /api/v1/docking` в Go API

## 6. Фармакокинетический мост (ГЭБ) — Этап 2 CS-NMD (Приоритет Medium) — ВЫПОЛНЕНО

- [x] **ORM-модель pk_bbb_profiles** — схема `cs_nmd`, поля `kp_uu_brain`, `pgp_efflux_ratio`, `plasma_protein_binding_fu`, `pk_model_params`
- [x] **Alembic миграция pk_bbb_profiles** — таблица в схеме `cs_nmd`
- [x] **Pydantic DTO pk_bbb_profiles** — `PkBbbProfileCreate/Response`
- [x] **FastAPI эндпоинты pk_bbb_profiles** — `POST/GET /api/v1/cs-nmd/pk-bbb-profiles`
- [x] **Go API типы и эндпоинты pk_bbb_profiles** — struct, DTO, handler, роуты
- [ ] **Модель PK расчета C_u,brain(t)** — двухкамерная модель, перевод дозы в концентрацию в мозге

## 7. Docker-развертывание и сквозное тестирование (Приоритет High)

- [ ] **Docker-развертывание всех сервисов** — `docker-compose.yaml` с Go API, Python API, PostgreSQL, ClickHouse, Redis
- [ ] **Сквозное тестирование Go→Python→Flutter** — запуск всех 3 сервисов, проверка `/parse` эндпоинта, проверка Flutter HealthCheckScreen

## 7. Научные парсеры (RCSB PDB, NCBI PubMed, ClinicalTrials.gov) (Приоритет High)

- [ ] **RCSB PDB парсер** — `RCSBParser(BaseParser)` через REST API `search.rcsb.org`, получение PDB ID, метаданных структуры белка
- [ ] **NCBI PubMed парсер** — `NCBIParser(BaseParser)` через E-utilities API `eutils.ncbi.nlm.nih.gov`, поиск статей, получение абстрактов
- [ ] **ClinicalTrials.gov парсер** — `ClinicalTrialsParser(BaseParser)` через REST API `clinicaltrials.gov/api/v2/studies`, получение клинических исследований
- [ ] **Регистрация всех научных парсеров в фабрике** — `factory.register("pdb", RCSBParser())`, `factory.register("pubmed", NCBIParser())`, `factory.register("clinicaltrials", ClinicalTrialsParser())`

## Определение готовности (Definition of Done) для каждой задачи

- Код коммитится в репозиторий
- Проходят линтеры соответствующего стека
- Проходят тесты (если применимо)
- Документация обновлена (ARCHITECTURE.MD, QUICKSTART.md при необходимости)
- Оператор одобрил коммит
