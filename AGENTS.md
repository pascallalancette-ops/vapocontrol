# VapoControl — Contexte implémentation (Hermes / OpenCode)

> Chargé automatiquement par Hermes et OpenCode.
> Rôle : implémentation, tests, features, PRs.

## Qu'est-ce que VapoControl

Une vapoteuse connectée combinée à une app mobile qui donne au vapoteur le contrôle réel de son usage.

À lire avant tout : [`ARCHITECTURE.md`](./ARCHITECTURE.md),
[`CLAUDE.md`](./CLAUDE.md) pour le contexte architecture complet.

## Rôle des agents

| Agent | Rôle | Quand |
|-------|------|-------|
| **Hermes** | Hub central — mémoire, rappel de sessions, orchestration, coordination des agents | Toujours (conversation principale) |
| **Claude Code** | Architecture, design produit, décisions structurantes, réponses aux questions ouvertes | Idéation, décisions techniques, design doc, revue |
| **OpenCode** | Implémentation — code, tests, refactoring, features, PRs | Dès que l'architecture est stabilisée |

## Stack

- **Python 3.12+** — backend (FastAPI, Pydantic, bleak)
- **App mobile** — React Native ou Flutter (à décider)
- **Firmware** — ESP32 C3/S3 (C++, Arduino ou ESP-IDF)
- **PostgreSQL + TimescaleDB** — stockage
- **pytest** — tests backend
- **BLE** — protocole de liaison téléphone↔vapoteuse

## Structure du projet

```
vapocontrol/
├── ARCHITECTURE.md          ← doc de fondation (évolue avec l'idéation)
├── CLAUDE.md                ← contexte pour Claude Code
├── AGENTS.md                ← ce fichier (Hermes + OpenCode)
├── README.md
├── pyproject.toml
├── .gitignore
├── src/vapocontrol/         ← package Python backend
├── app/                     ← app mobile (à créer)
├── firmware/               ← code embarqué ESP32 (à créer)
└── tests/
    ├── conftest.py
    └── test_*.py
```

## Commandes essentielles

```bash
# Environnement
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# Tests
pytest
pytest -m "not slow"
pytest --cov=src/vapocontrol --cov-report=term-missing

# Qualité
ruff check src/ tests/
ruff format --check src/ tests/
mypy src/
```

## Conventions d'implémentation

- **Type hints** partout — public et interne
- **Docstrings en français** — style Google
- **Pydantic** pour tous les modèles de données domaine
- **Pas de SQL brut** hors de la couche store
- **TDD** — fichier de test avant implémentation
- **Commit messages en français** : `feat:`, `fix:`, `refactor:`, `docs:`, `test:`

## Règles pour OpenCode

1. Travailler dans une branche dédiée par feature / bug — jamais sur `main`
2. Tests d'abord (fichier de test avant implémentation)
3. Commits en français — messages conventionnels (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`)
4. PR description en français
5. Pas de modification du modèle de données sans décision architecturale préalable (Claude Code)
6. Les contrats d'interface (modèles Pydantic, endpoints API, specs BLE) sont des actifs défendables — qualité disproportionnée sur ces fichiers
7. Ne pas toucher au dossier `firmware/` ni `app/` sans que le contexte soit chargé

## Décisions en cours

Les questions architecturales sont listées dans ARCHITECTURE.md (section "Questions ouvertes")
et CLAUDE.md (section "Décisions ouvertes").
Tant qu'elles ne sont pas tranchées, OpenCode se concentre sur :
- Le squelette backend (structure, dépendances, tests qui passent à vide)
- Les modèles de données préliminaires (à faire valider ensuite)
- L'infra de build et qualité (pytest, ruff, mypy, CI)

Les décisions fermes migrent ici au fil de l'avancement.
