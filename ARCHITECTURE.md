# VapoControl — Architecture

> **Document vivant.** Évolue au fil de l'idéation avec Claude Code.
> Les décisions figées migrent dans CLAUDE.md et AGENTS.md.

## Vision produit

Une vapoteuse connectée dont on peut **programmer, suivre et limiter l'usage** depuis un téléphone.
Pas un gadget — un outil de réduction des risques et de maîtrise de la dépendance.

### Concepts clés

- **Session** — une période d'utilisation (tire → durée → volume)
- **Limite** — règle programmable (nb de tiges/heure, plage horaire, palier progressif)
- **Profil** — courbe de détox souhaitée (ex: -10% par semaine)
- **Analytics** — visualisation de la consommation dans le temps

### Personas

1. **Le contrôleur** — veut doser, limiter, descendre progressivement
2. **Le curieux** — veut savoir combien il vape sans forcément limiter
3. **Le détox** — programme une descente sur N semaines puis arrêt

---

## Architecture pressentie (à challenger)

```
┌──────────────────────────────────────────────────┐
│                   App Mobile                       │
│  (React Native / Flutter)                         │
│  Dashboard │ Profil │ Analytics │ Paramètres      │
└────────────┬─────────────────────────────┬────────┘
             │ BLE                    │ HTTPS/WSS
             ▼                        ▼
┌──────────────────────┐   ┌──────────────────────┐
│    Vapoteuse (ESP32)  │   │   Backend (FastAPI)   │
│  Firmware connecté    │   │   Auth │ API │ Store   │
│  Capteurs │ Batterie  │   │   Analytics │ Webhook  │
│  Actuateur (lock)     │   └──────────┬───────────┘
└──────────────────────┘              │
                                      ▼
                              ┌────────────────┐
                              │   PostgreSQL    │
                              │ + TimescaleDB   │
                              └────────────────┘
```

## Composants système

### 1. Vapoteuse (firmware ESP32)

- Connexion BLE au téléphone (mode appairage)
- Capteurs : tirage (flow sensor), température coil, niveau batterie, volume e-liquide
- Actuateurs : lock physique (bloque le tirage si limite atteinte)
- Stockage local des logs de session (fallback sans mobile)
- LED RGB feedback (vert = ok, orange = approche limite, rouge = bloqué)

### 2. App mobile

- Connexion BLE à la vapoteuse
- Dashboard temps réel : coups en cours, budget du jour, batterie
- Gestion des limites : par session, par heure, par jour, plages horaires
- Profil de détox : objectif de réduction linéaire ou exponentiel
- Analytics historiques : graphiques, tendances, patterns
- Mode hors-ligne : les stats se synchronisent au prochain appairage

### 3. Backend API

- Authentification (email, sans OAuth au début)
- Stockage des profils, limites, sessions
- Agrégation analytics (périodes, tendances, projections)
- WebSocket pour notifications push (limite atteinte, conseil)

### 4. Base de données

- PostgreSQL : comptes utilisateurs, profils, configurations
- TimescaleDB hypertables : séries temporelles de sessions de tirage
- Cache (Redis) optionnel pour le realtime

---

## Questions ouvertes (à trancher avec Claude Code)

### Produit / UX
- [ ] Faut-il un mode "free" sans compte ? (données locales seulement)
- [ ] La vapoteuse doit-elle pouvoir bloquer physiquement le tirage ?
- [ ] Combien de profils de détox ? (prédéfinis ou custom)
- [ ] Notifications par push ou in-app seulement ?
- [ ] Partager anonymement ses stats avec une communauté ?

### Technique
- [ ] React Native vs Flutter pour l'app mobile ?
- [ ] BLE direct téléphone↔vapoteuse, ou bridge supplémentaire ?
- [ ] Combien de données de télémétrie stocker ? (granularité, rétention)
- [ ] Faut-il un mode offline-first avec sync différée ?
- [ ] Quel protocole de communication avec la vapoteuse ? (custom BLE GATT, protobuf ?)

### Hardware
- [ ] ESP32 C3 vs S3 pour le firmware ?
- [ ] Capteur de tirage : MEMS flow sensor ou différentiel de pression ?
- [ ] Batterie : combien de mAh pour une journée d'usage ?
- [ ] Verrouillage physique : servo moteur ou électro-aimant ?

---

## Glossaire

| Terme | Définition |
|-------|-----------|
| **Tire / puff** | Unité atomique d'inhalation |
| **Session** | Série de tirs consécutifs |
| **Limite** | Règle programmable (X tirs/Y minutes) |
| **Palier** | Niveau de réduction dans un profil de détox |
| **Lock** | Blocage physique du tirage par la vapoteuse |
