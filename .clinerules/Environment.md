# Environment & Tooling Rules (QNC Workspace)

This workspace operates on **Windows (PowerShell)** and combines three ecosystems: **Python (ML/AI)**, **Go (Core Backend)**, and **Flutter/Dart (Client App)**. Strictly adhere to these execution rules:

## 1. Python & Machine Learning (`pixi`)

- **Single Shared Environment:** All Python code across the root `QNC` repository, research submodules (`AudioDRT`, `QNeuroChains`, `QNCognitome`, `QNeuroCompass`), and `QNCApp/services/python` uses the unified Pixi environment located at the root (`C:\_\QNC\.pixi`).
- **Forbidden Commands:** **NEVER** run raw `pip`, `conda`, `uv`, `poetry`, or bare `python` outside the Pixi environment.
- **Package Management (run from `C:\_\QNC`):**
  - Install Conda / scientific packages: `pixi add <package>`
  - Install PyPI-only packages: `pixi add --pypi <package>`
  - Remove packages: `pixi remove <package>` / `pixi remove --pypi <package>`
  - Inspect environment: `pixi list` or `pixi tree`
- **Execution:** Always run scripts, notebooks, and servers via `pixi run <command>` (e.g., `pixi run python ...`, `pixi run uvicorn ...`, `pixi run pytest`).
- **Lock files:** `pixi.toml` and `pixi.lock` are tracked in Git. Do not remove `pixi.lock` from tracking.
- **Hardware Constraint:** Local development runs on CPU (AMD Ryzen 5 5500U). Do not install CUDA or DirectML / ROCm packages into the default local environment.
- **Versions:** Python version and dependency versions change only with operator approval.
- **New dependencies:** Adding a new library requires operator approval.

## 2. Go Backend (`QNCApp/services/go`)

- **Toolchain:** Uses the globally installed system `go` compiler (`go 1.27+`).
- **Working Directory:** Always execute `go` commands (`go run .`, `go test ./...`, `go mod tidy`, `go vet`, `govulncheck`) strictly inside `QNCApp/services/go` where `go.mod` (`module github.com/QNC-OS/QNCApp/services`) resides.
- **Dependencies:** Always run `go mod tidy` after adding or removing external imports.
- **Versions:** Go version and dependency versions change only with operator approval.
- **Vulnerability scanning:** Run `govulncheck ./...` before commit if the tool is installed.

## 3. Flutter & Dart (`QNCApp/apps/client`)

- **Version Management (`FVM`):** The Flutter SDK version is pinned via `.fvmrc` inside `QNCApp/apps/client`.
- **Forbidden Commands:** **NEVER** invoke global `flutter` or `dart` commands directly.
- **Execution:** Always prefix commands with `fvm` and run them strictly inside `QNCApp/apps/client`:
  - Dependencies: `fvm flutter pub get` / `fvm flutter pub add <package>`
  - Static analysis & tests: `fvm dart analyze` / `fvm flutter test`
  - Local Web preview on Windows: `fvm flutter run -d edge` (supported target platforms: `android`, `ios`, `web`).
- **Versions:** Flutter SDK version and dependency versions change only with operator approval.

## 4. Terminal & Shell Standards

- Write commands compatible with **Windows PowerShell**. Avoid Unix-only syntax (`rm -rf`, `export VAR=...`, `&&` chaining in older shells); use PowerShell cmdlets or `;` separators instead.
- Shell-скрипты `.sh` (например, из `QNeuroChains/scripts/`) запускать через Git Bash или WSL, не в PowerShell.

## 5. MLOps / ClearML

- ClearML can be run locally (free version) or against a remote server. Confirm with the operator which deployment to use before running `clearml-...` commands.
- All ML experiments must be registered in ClearML Tasks.

## 6. VS Code Integration

- Flutter SDK path is configured in the root `.vscode/settings.json`. Workspace must be opened at the root `C:\_\\QNC` (not inside `QNCApp`) for relative paths to resolve correctly.\_\\
- Do **NOT** create nested `.vscode` directories inside `QNCApp`.
