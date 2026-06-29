# VapoControl

> Une vapoteuse connectée, pilotée par une app — pour maîtriser sa consommation en toute conscience.

## Thèse du produit

Le vapotage est une alternative — mais sans suivi, il devient une nouvelle dépendance qu'on ne voit pas.
VapoControl combine une **vapoteuse IoT** (BLE/WiFi) et une **application mobile** qui donne au vapoteur
le contrôle réel de son usage : tracking, limites, détox progressive, analytics.

## Stack cible (à valider avec Claude Code)

| Composant | Technologie candidate | Rôle |
|-----------|----------------------|------|
| Firmware vapoteuse | ESP32 / C++ | Connectivité BLE, capteurs, actuateurs |
| App mobile | React Native ou Flutter | UI vapoteur, settings, dashboard |
| Backend | Python 3.12 / FastAPI | API REST + WebSocket, auth, analytics |
| Base de données | PostgreSQL + TimescaleDB (time-series) | Données d'usage, profils utilisateurs |
| BLE Bridge | Python (sur mobile ou bridge dédié) | Communication avec la vapoteuse |

## Arborescence

```
vapocontrol/
├── ARCHITECTURE.md          ← document de fondation (évolue avec l'idéation)
├── CLAUDE.md                ← contexte pour Claude Code
├── AGENTS.md                ← contexte pour Hermes + OpenCode
├── README.md                ← ce fichier
├── pyproject.toml
├── .gitignore
├── src/
│   └── vapocontrol/         ← package Python (backend)
├── app/                     ← code mobile (React Native / Flutter)
├── firmware/                ← code embarqué (ESP32)
└── tests/                   ← tests backend
```

## Démarrage (backend)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest                          # vérifier que tout roule
```

## Workflow multi-agent

| Agent | Rôle |
|-------|------|
| **Hermes** | Hub central — mémoire, coordination, orchestration |
| **Claude Code** | Architecture, design produit, décisions techniques structurantes |
| **OpenCode** | Implémentation — code, tests, features, PRs |

Voir `AGENTS.md` pour les règles précises.

---

*Idéation en cours — ARCHITECTURE.md évolue avec les décisions.*
