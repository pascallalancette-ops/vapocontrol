# VapoControl — Architecture Context (Claude Code)

> Chargé automatiquement par Claude Code.
> Rôle : idée, architecture, design produit, décisions structurantes.

## Qu'est-ce que VapoControl

**One-liner :** Une vapoteuse connectée combinée à une app mobile qui donne au vapoteur le contrôle réel de son usage.

**Thèse :** Le vapotage est une alternative à la cigarette — mais sans suivi, il devient une nouvelle dépendance invisible. VapoControl rend l'usage mesurable, programmable et progressivement réductible.

## Décisions architecturales (à valider)

1. **Offline-first** — la vapoteuse et l'app doivent fonctionner sans connexion internet. Le backend est un plus, pas une dépendance.
2. **BLE comme protocole de liaison** — communication téléphone↔vapoteuse en Bluetooth Low Energy. Simple, ubiquitaire, basse consommation.
3. **Privacy by design** — les données d'usage appartiennent à l'utilisateur. Pas de télémétrie forcée. Anonymisation possible.
4. **Séparation firmware / app / backend** — trois artefacts indépendants, liés par des contrats d'interface (protobuf ou JSON over BLE GATT).

Lire l'architecture complète : [`ARCHITECTURE.md`](./ARCHITECTURE.md)

## Stack candidate

| Composant | Choix | Pourquoi |
|-----------|-------|----------|
| Firmware | **ESP32** (C3 ou S3) | BLE natif, basse consommation, large écosystème |
| App mobile | **React Native** ou **Flutter** | À décider — portabilité, perf BLE, maturité des bindings |
| Backend | **Python 3.12 / FastAPI** | Rapidité de dev, typage fort, écosystème data |
| BDD temps réel | **PostgreSQL + TimescaleDB** | Hypertables pour les séries de tirs |
| BLE bridge | **bleak** (Python) ou **Native BLE** (mobile) | Selon l'architecture retenue |
| Auth | **Simple email + JWT** | Pas d'OAuth en v1 |

## Structure du projet

```
vapocontrol/
├── ARCHITECTURE.md      ← document de fondation
├── CLAUDE.md            ← ce fichier
├── AGENTS.md            ← Hermes + OpenCode
├── pyproject.toml
├── src/vapocontrol/     ← backend Python
├── app/                 ← app mobile
├── firmware/           ← code ESP32
└── tests/
```

## Commandes clés

```bash
source .venv/bin/activate
pip install -e ".[dev]"
pytest                          # tests backend
ruff check src/ tests/
mypy src/
```

## Standards de code

- **Type hints** partout
- **Docstrings en français** — style Google
- **Pydantic** pour tous les modèles de données
- **TDD** — fichier de test avant implémentation
- **Pas de SQL brut** hors de la couche store

## Décisions ouvertes (À TRANCHER D'ABORD)

1. **React Native vs Flutter** — regarder l'état des bindings BLE pour chaque
2. **Profils de détox : prédéfinis ou custom ?** — impact sur le data model
3. **Protocole BLE : custom GATT service ou protobuf ?** — impact sur la couche transport
4. **Verrouillage physique : nécessaire ou pas ?** — impact sur le design hardware
5. **Granularité des données stockées** — chaque tir ou agrégations minutes ?

Voir la section "Questions ouvertes" de ARCHITECTURE.md pour la liste complète.

## Anti-patterns à éviter

- **Ne pas faire du backend-first** — le cœur du produit, c'est l'app + la vapoteuse
- **Ne pas ignorer le offline** — un vapoteur doit pouvoir vaper sans réseau
- **Ne pas sur-architecturer le backend en v1** — une API simple + PostgreSQL suffit
- **Ne pas négliger la consomation BLE** — la vapoteuse tient sur batterie
