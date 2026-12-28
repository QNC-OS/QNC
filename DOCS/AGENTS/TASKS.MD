# QNC — Список задач (TASKS.MD)

Атомарные задачи для реализации архитектуры. Статус: [x] выполнено / [ ] не начато.

Заметка: выполненные задачи перенесены в `DOCS/Archive/TASKS_COMPLETED.md`. Актуальный файл содержит только невыполненное.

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
- [ ] **API эндпоинт энтальпии в Go API** — `POST /api/v1/enthalpy/score` в `QNCApp/services/go/main.go`

## 5. Докинг и биомолекулярное взаимодействие (Приоритет Medium)

- [ ] **Определить место докинг-модуля** — QNeuroChains vs QNCApp/services/modules
- [ ] **Реализовать базовый докинг** (лиганд-белок) — `QNeuroChains/interactomics/`
- [ ] **Добавить API эндпоинт докинга** — `POST /api/v1/docking` в Go API

## 6. Docker-развертывание и сквозное тестирование (Приоритет High)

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
