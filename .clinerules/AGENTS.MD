# Agent Architecture & Workflow Guidelines (QNC Ecosystem)

## 1. Repository & Submodule Topology

`QNC` is an umbrella meta-repository. The following directories are **independent Git submodules** with their own remotes and commit histories:

- `QNCApp/` — Main product monorepo (`github.com/QNC-OS/QNCApp`).
- `AudioDRT/` — Audio diffusion, adapters (CLAP/CLIP/MusicGen), and processing pipelines.
- `QNeuroChains/` (includes nested `QNChainRL/`) — Computational neurodynamics, interactomics, and RL models.
- `QNCognitome/` — Cognitive modeling modules.
- `QNeuroCompass/` (includes `clinicalcompass2026_Resonance/`) — Clinical CDSS reference stack (FastAPI + React/React Native).
- `Neuroscience_VC/` — Legal, governance, and venture documentation.

### Strict Git Rules for Agents

- **Never** treat submodule files as part of the root `QNC` git history.
- Before checking `git status`, staging, or committing changes inside `QNCApp` (or any other submodule), `cd` into that specific submodule directory first.
- **Never** commit ignored caches, SDKs, or build artifacts (`.pixi/`, `.fvm/`, `.dart_tool/`, `build/`, `*.exe`, `*.iml`, `.idea/`, `.env`, or nested `.vscode/`).
- Keep `pubspec.lock`, `.fvmrc`, `go.mod`, `go.sum`, `pixi.toml`, and `pixi.lock` tracked in version control.

## 2. Service Boundaries (`QNCApp`)

- **`apps/client` (Flutter / Dart):** Cross-platform UI (`android`, `ios`, `web`, package ID `com.qncos.qncapp`). Communicates **only** with the Go Core API (`services/go`). Never connect the Flutter client directly to Python ML workers or databases.
- **`services/go` (Go):** Primary API Gateway, authentication, business logic, database persistence, task orchestration, and high-throughput non-ML computations. Communicates internally with `services/python` via REST/HTTP or gRPC.
- **`services/python` & `services/modules` (Python / FastAPI):** Isolated ML/AI inference and computational modeling worker. Wraps domain algorithms (e.g., `genotypers` and research modules).
- **Isolation Rule:** Do **NOT** mix JS/TS dependencies or legacy code from `QNeuroCompass/clinicalcompass2026_Resonance` into `QNCApp`.

## 3. Coding & Naming Conventions

- **Naming:** Use `Q` / `QNC` / `QNCApp` prefixes consistently. Avoid using the word "quantum" in code, documentation, or naming.
- **Type Safety:** Enforce strict typing across all three stacks — Pydantic models and type hints in Python, explicit structs/interfaces and error handling in Go, and strong typing with `flutter_lints` in Dart.
