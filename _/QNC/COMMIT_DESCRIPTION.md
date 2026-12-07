## Commit Description for QNC Repository

### Changes to Commit

This commit updates two Git submodules with the following changes:

#### 1. QNCApp (submodule update: 5140d23 → 82e4091)
- **Flutter client dependencies**: Updated `pubspec.lock` and `pubspec.yaml` with new dependencies
- **Documentation**: Added `docs/DESIGN/DESIGN.MD` and `docs/DESIGN/theme.dart` containing design specifications
- **Python scientific parser**: Created `QNCApp/services/python/scientific_parser/` with:
  - VK API parser with scheduler support
  - Configuration files (base_parser.py, config.py, vk_config.example.yaml)
  - Dispatcher, main entry point, models, and scheduler modules
  - ClearML client integration for experiment tracking
- **VS Code settings**: Updated `.vscode/settings.json` and `.gitignore` for the client app

#### 2. QNeuroChains (submodule update)
- Documentation finalization: `docs/` directory restructuring
- Renamed `{01_operators_and_ontology.md.md => 01_operators_and_ontology.md}`
- Renamed README files from `README.md` to `README.MD` across nested submodules
- Updated interactomics cellular and molecular structure README files

### Commit Format
Following QNC conventions: `scope: краткое описание`

**Recommended commit message:**
```
QNCApp: update Flutter dependencies and add scientific parser with VK API and docs
QNeuroChains: finalize foundations directory and rename README files
```

### Important Notes
- This commit addresses the previous gap where `QNCApp/docs` and `QNCApp/services/python/scientific_parser` changes were not documented in the submodule commit description
- Ensure all DTO/struct/Pydantic model changes are synchronized across Go (QNCApp/services/go), Python (QNCApp/services/python), and Dart (QNCApp/apps/client) stacks
- Verify no secrets or `.env` files are included in the changes
- Run `go vet ./...` and `govulncheck ./...` in QNCApp/services/go if Go code was affected
- Run `fvm dart analyze` in QNCApp/apps/client if Flutter code was affected
- Run `pixi run pytest` and `pixi run ruff check .` in root QNC for Python changes