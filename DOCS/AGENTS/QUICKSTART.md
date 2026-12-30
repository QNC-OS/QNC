# QNC — Быстрый старт (QUICKSTART)

Это руководство поможет развернуть репозиторий QNC с нуля и запустить все три стека:
Python (Pixi), Go Core API и Flutter-клиент.

## 1. Обзор архитектуры

```
Flutter-клиент (QNCApp/apps/client)
        │ HTTP/REST
        ▼
Go Core API (QNCApp/services/go) ───▶ Python/ML-воркеры (REST/gRPC)
        │
        ▼
    ClickHouse / PostgreSQL / YTsaurus
```

| Стек | Путь | Технологии | Роль |
|------|------|------------|------|
| Python / ML (scientific_parser) | `QNCApp/services/python/scientific_parser` | FastAPI, uvicorn, httpx, APScheduler, ClearML | Парсинг VK, автопланирование, диспатч |
| Python / ML (cs_nmd) | `QNCApp/services/python/cs_nmd` | FastAPI, uvicorn, SQLAlchemy, Alembic | Молекулярный датасет CS-NMD (8 сущностей) |
| Python / ML (molecular) | `QNCApp/services/python/molecular` | FastAPI, uvicorn, RDKit | Энтальпийный скор, докинг лиганд-белок |
| Go Core API | `QNCApp/services/go` | Go 1.27+ | Роутинг, аутентификация, прокси к Python/ClickHouse |
| Flutter-клиент | `QNCApp/apps/client` | Flutter, DivKit, yx_state, yx_scope, yx_navigation | UI, только через Go API |

## 2. Предварительные требования

Установите перед началом:

- **Git** с поддержкой `submodule`
- **Pixi** — единое Python-окружение (https://pixi.sh)
- **Go 1.27+** — системный компилятор
- **Flutter SDK через FVM** — версия зафиксирована в `.fvmrc`
- **Docker** (опционально, для локального ClickHouse/PostgreSQL)

## 3. Клонирование репозитория с подмодулями

```powershell
# Клонировать рекурсивно (включая все подмодули)
git clone --recurse-submodules https://github.com/QNC-OS/QNC.git
cd QNC

# Если уже клонировали без --recurse-submodules:
git submodule update --init --recursive

# Проверить статус подмодулей (все должны быть на ветке dev)
git submodule status
```

Ожидаемый вывод `git submodule status` — все подмодули на ветке `dev`, без detached HEAD.

## 4. Python стек (Pixi)

Все команды Python выполняются **только** через `pixi run` из корня репозитория `C:\_\QNC`.

### 4.1 Установка окружения

Зависимости устанавливаются автоматически при первом запуске через `pixi run`. Нет необходимости в отдельной команде установки.

### 4.2 Переменные окружения

```powershell
# Скопировать шаблон
Copy-Item .env.example .env

# Отредактировать .env, заполнив VK_ACCESS_TOKEN и прочие значения
```

Обязательные переменные (без них парсер VK не будет работать):
- `VK_ACCESS_TOKEN` — токен доступа к VK API

Опциональные (Telegram/YouTube парсеры, добавляются при реализации):
- `TELEGRAM_API_ID` — API ID для Telethon
- `TELEGRAM_API_HASH` — API Hash для Telethon
- `TELEGRAM_PHONE` — телефон для сессии Telethon

Опциональные (ClearML):
- `CLEARML_ENABLED=true` и пары `CLEARML_API_HOST` / `CLEARML_API_ACCESS_KEY` / `CLEARML_API_SECRET_KEY`

### 4.3 Запуск тестов

```powershell
pixi run pytest
```

Property-based тесты (Hypothesis) собираются как обычные pytest-тесты и запускаются той же командой. При необходимости запустить только их:

```powershell
pixi run pytest -k hypothesis
```

Ожидается: все тесты в `QNCApp/services/python/scientific_parser/tests/` проходят.

### 4.4 Запуск FastAPI-серверов

#### wissenschaftlicher парсер (scientific_parser)
Рабочая директория: `QNCApp/services/python` (где лежит `main.py` и `scientific_parser/`).

```powershell
cd QNCApp/services/python
pixi run uvicorn scientific_parser.main:app --reload --host 0.0.0.0 --port 8000
```

Проверка: `http://localhost:8000/health` должен вернуть `{"status":"ok"}`.
Эндпоинт `POST /parse` принимает параметры `platform` (vk, telegram, youtube, vk_video), `source_id` (domain, channel, URL) и `count`.

#### CS-NMD сервер (cs_nmd)
Рабочая директория: `QNCApp/services/python` (где лежит `cs_nmd/main.py`).

```powershell
cd QNCApp/services/python
pixi run uvicorn cs_nmd.main:app --reload --host 0.0.0.0 --port 8001
```

Проверка: `http://localhost:8001/health` должен вернуть `{"status":"ok"}`.
CS-NMD эндпоинты Python FastAPI:
- `POST /api/v1/cs-nmd/molecules` — создать молекулу
- `GET /api/v1/cs-nmd/molecules/{mol_id}` — получить молекулу
- `POST /api/v1/cs-nmd/conformer-ensembles` — создать ансамбль конформаций
- `GET /api/v1/cs-nmd/conformer-ensembles/{ensemble_id}` — получить ансамбль
- `POST /api/v1/cs-nmd/target-interactions` — создать взаимодействие лиганд-мишень
- `GET /api/v1/cs-nmd/target-interactions/{interaction_id}` — получить взаимодействие
- `POST /api/v1/cs-nmd/pk-bbb-profiles` — создать профиль ГЭБ
- `GET /api/v1/cs-nmd/pk-bbb-profiles/{pk_id}` — получить профиль ГЭБ
- `GET /api/v1/cs-nmd/pk-bbb-profiles` — список профилей ГЭБ
- `POST /api/v1/cs-nmd/brain-parcellations` — создать атлас мозга
- `GET /api/v1/cs-nmd/brain-parcellations/{atlas_id}` — получить атлас по ID
- `GET /api/v1/cs-nmd/brain-parcellations` — список атласов
- `POST /api/v1/cs-nmd/pharmacological-sessions` — создать фармакологическую сессию
- `GET /api/v1/cs-nmd/pharmacological-sessions/{session_id}` — получить сессию по ID
- `GET /api/v1/cs-nmd/pharmacological-sessions` — список сессий
- `POST /api/v1/cs-nmd/neuroimaging-tensors` — создать нейровизуализационный тензор
- `GET /api/v1/cs-nmd/neuroimaging-tensors/{tensor_id}` — получить тензор по ID
- `GET /api/v1/cs-nmd/neuroimaging-tensors` — список тензоров
- `POST /api/v1/cs-nmd/cognitome-phenotypes` — создать когнитомный фенотип
- `GET /api/v1/cs-nmd/cognitome-phenotypes/{pheno_id}` — получить фенотип по ID
- `GET /api/v1/cs-nmd/cognitome-phenotypes` — список фенотипов

#### Молекулярный сервер (molecular)
Рабочая директория: `QNCApp/services/python` (где лежит `molecular/main.py`).

```powershell
cd QNCApp/services/python
pixi run uvicorn molecular.main:app --reload --host 0.0.0.0 --port 8002
```

Проверка: `http://localhost:8002/health` должен вернуть `{"status":"ok"}`.
Молекулярные эндпоинты Python FastAPI:
- `POST /api/v1/molecular/enthalpy/score` — энтальпийный скор молекулы
- `POST /api/v1/molecular/docking` — докинг лиганд-белок (статус: заглушка)

## 5. Go Core API

Рабочая директория: `QNCApp/services/go` (где лежит `go.mod`).

```powershell
cd QNCApp/services/go
go mod tidy
go build ./...
go run .
```

Ожидаемый вывод: `QNCApp Go Core API is ready`.

> **Важно:** в `main.go` реализованы эндпоинты `GET /health`, `GET /api/v1/users/{id}`, `GET /api/v1/users`, `POST /api/v1/proxy/parse` (прокси к Python-воркеру на `http://localhost:8000/parse`), `POST /api/v1/enthalpy/score`, а также CS-NMD молекулярный слой: `POST/GET /api/v1/cs-nmd/molecules`, `POST/GET /api/v1/cs-nmd/conformer-ensembles`, `POST/GET /api/v1/cs-nmd/target-interactions`.

### Проверка статического анализа

```powershell
go vet ./...
```

Если установлен `govulncheck`:
```powershell
govulncheck ./...
```

## 6. Flutter-клиент

Рабочая директория: `QNCApp/apps/client`. Все команды через `fvm`.

```powershell
cd QNCApp/apps/client
fvm flutter pub get
fvm dart analyze
fvm flutter test
fvm flutter run -d edge
```

> **Важно:** Flutter-клиент интегрирован с Go API через сервис `ApiService` (`lib/services/api_service.dart`). Страница `HealthCheckScreen` вызывает `GET /health` на `http://localhost:8080/health`. Для проверки соединения запустите Go Core API, затем Flutter-клиент и нажмите кнопку "Проверить соединение".

## 7. Проверка сквозного взаимодействия (реализовано)

Полное взаимодействие Flutter → Go API → Python реализовано. Для проверки:

1. Запустить Python FastAPI: `cd QNCApp/services/python && pixi run uvicorn scientific_parser.main:app --host 0.0.0.0 --port 8000`
2. Запустить Go Core API: `cd QNCApp/services/go && go run .` (порт 8080)
3. Запустить Flutter-клиент: `cd QNCApp/apps/client && fvm flutter run -d edge`
4. Проверить `GET /health` на обоих сервисах
5. Проверить `POST /parse` на Python API: `POST http://localhost:8000/parse` с телом `{"platform": "vk", "source_id": "vendogor", "count": 5}`
6. Проверить прокси Go API: `POST http://localhost:8080/api/v1/proxy/parse` с телом `{"source_id": "vendogor", "count": 5}`

## 8. Docker-инфраструктура (опционально, для локальной разработки)

Запуск PostgreSQL и ClickHouse:

```powershell
docker compose up -d
```

### Подключение DBeaver к локальной PostgreSQL

1. Установите DBeaver Community Edition.
2. Создайте новое соединение: **PostgreSQL**.
3. Параметры подключения:
   - **Host:** `localhost`
   - **Port:** `5432`
   - **Database:** `qnc` (или значение из `docker-compose.yaml`)
   - **Username:** `qnc_user` (или значение из `.env`)
   - **Password:** значение из `.env`
4. Нажмите **Test Connection**, затем **Finish**.
5. В браузере баз данных появится схема `py_schema` с таблицами: `sources`, `parse_jobs`, `posts_meta`, `schedules`.

### Остановка инфраструктуры

```powershell
docker compose down
```

---

## 9. Линтинг и статический анализ

| Стек | Команда | Где выполнять |
|------|---------|---------------|
| Python (ruff) | `pixi run ruff check .` | корень репозитория |
| Python (ruff format) | `pixi run ruff format --check` | корень репозитория |
| Go (vet) | `go vet ./...` | `QNCApp/services/go` |
| Go (vulncheck) | `govulncheck ./...` | `QNCApp/services/go` |
| Flutter (analyze) | `fvm dart analyze` | `QNCApp/apps/client` |
| Python (pytest) | `pixi run pytest` | корень репозитория |

## 9. Структура репозитория

```
C:\_\QNC\
├── .env.example          # Шаблон переменных окружения
├── pixi.toml             # Pixi зависимости Python
├── pixi.lock             # Замкнутые версии Python-пакетов
├── DOCS/AGENTS/          # Техническая документация (QUICKSTART, ARCHITECTURE, TASKS, DEV_ROADMAP)
├── README.md             # Теоретическое описание проекта (не техническое)
├── .clinerules/          # Правила разработки (AGENTS.md, Environment.md, TECH_STACK.md)
├── .vscode/              # Настройки VS Code
├── DOCS/                 # Дополнительная документация (IMG/)
├── examples/             # Примеры (заглушки)
├── PATENTS/              # Патентная документация
├── tools/                # Вспомогательные инструменты
├── .pytest_cache/        # Кэш pytest (не коммитится)
├── AudioDRT/             # Сабмодуль: аудиодиффузия / CLAP / CLIP / MusicGen
├── auto-farm/            # Сабмодуль
├── Neuroscience_VC/      # Сабмодуль
├── QNCApp/               # Сабмодуль: основная прикладная часть
│   ├── apps/client/      # Flutter-клиент
│   ├── docs/             # DESIGN/, notes/
│   ├── services/
│   │   ├── go/           # Go Core API (main.go, go.mod)
│   │   ├── modules/      # (пусто / в разработке)
│   │   └── python/
│   │       └── scientific_parser/  # FastAPI-сервис парсинга VK
│   └── README.MD         # Заглушка
├── QNCognitome/          # Сабмодуль
├── QNeuroChains/         # Сабмодуль (вложенный подмодуль QNChainRL)
├── QNeuroCompass/        # Сабмодуль (вложенный clinicalcompass2026_Resonance)
└── .gitmodules           # Описание всех сабмодулей
```

## 10. Troubleshooting

| Проблема | Решение |
|----------|---------|
| `pixi` не найден | Установите Pixi: https://pixi.sh, затем перезапустите терминал |
| `go` не найден | Установите Go 1.27+ и добавьте в PATH |
| `fvm` не найден | Установите FVM: по [ссылке](https://github.com/btwld/fvm/releases) или через `dart pub global activate fvm`, добавьте в PATH |
| Тесты не импортируют `scientific_parser` | Убедитесь, что запускаете из корня репозитория через `pixi run pytest` |
| VK API возвращает ошибку авторизации | Проверьте `VK_ACCESS_TOKEN` в `.env` |
| Flutter не видит SDK | Убедитесь, что `.fvmrc` существует и путь к SDK указан в `.vscode/settings.json` |
| Подмодули в detached HEAD | Выполните `git submodule update --init --recursive` |