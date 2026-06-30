# docker-inspector — Roadmap

Outil TUI Go pour inspecter et nettoyer en toute sécurité les ressources Docker (images, conteneurs, volumes, build cache) avec conscience ddev.

**Repo :** https://github.com/JMaxant/docker-inspector  
**Module :** `github.com/JMaxant/docker-inspector`  
**Stack :** Go · cobra · bubbletea · lipgloss · Docker SDK v27

---

## Étape 1 — Fondations : module, CLI skeleton, premier appel Docker

**Objectif :** `docker-inspector status` affiche les chiffres bruts (équivalent `docker system df`).

**À faire :**
- `go mod init github.com/JMaxant/docker-inspector`
- Structure de dossiers (`cmd/`, `internal/docker/`)
- Commande `status` avec cobra
- Premier appel au Docker SDK

**Concepts Go nouveaux :**
- `cobra` — différent d'un router HTTP, pas de requête/réponse mais des commandes/flags
- `context.Background()` vs contexte HTTP
- Docker SDK client (`client.NewClientWithOpts`, `client.FromEnv`)

---

## Étape 2 — Modélisation des données

**Objectif :** Définir ses propres structs métier indépendantes de l'API Docker.

**À faire :**
- Structs `Resource`, `ResourceType`, `RiskLevel`
- Mapper les types Docker vers ces structs
- Méthodes d'affichage (`.String()`, `.Color()`)

**Concepts Go nouveaux :**
- Typage fort des domaines métier
- `iota` pour les enums
- Méthodes sur structs non-liées à une interface HTTP

---

## Étape 3 — Heuristique de risque + intégration ddev

**Objectif :** Chaque volume est classé `SAFE / RISKY / UNKNOWN`.

**À faire :**
- Parser `ddev list --json-output` via `os/exec`
- Croiser avec les labels Docker des volumes (`com.ddev.site-name`)
- Gérer le cas où ddev n'est pas installé

**Concepts Go nouveaux :**
- `os/exec` — lancer des processus externes
- Parsing JSON dans des structs Go (`encoding/json`)
- Gestion d'erreur gracieuse pour dépendances optionnelles

**Heuristique :**
| Condition | Classification |
|---|---|
| Label ddev + projet dans `ddev list` | `RISKY` |
| Label ddev + projet absent de `ddev list` | `SAFE` |
| Pas de label, aucun conteneur attaché | `SAFE` |
| Pas de label, conteneur arrêté | `UNKNOWN` |

---

## Étape 4 — Premier TUI avec Bubbletea

**Objectif :** `docker-inspector analyze` ouvre une table navigable (haut/bas, filtres par risque).

**À faire :**
- Modèle bubbletea (`Model`, `Init`, `Update`, `View`)
- Table avec `lipgloss` pour le style
- Navigation clavier, filtre par `RiskLevel`

**Concepts Go nouveaux :**
- Architecture Elm (Model / Update / View) — paradigme fonctionnel
- Gestion des messages/events bubbletea (`tea.Msg`, `tea.Cmd`)
- `lipgloss` pour les couleurs et l'alignement terminal

---

## Étape 5 — Actions de nettoyage

**Objectif :** `docker-inspector clean` — sélection dans la TUI, confirmation, suppression réelle.

**À faire :**
- Sélection multi-ressources dans la table
- Écran de confirmation récapitulatif
- Appels Docker pour supprimer (volumes, images, conteneurs)
- Feedback en temps réel

**Concepts Go nouveaux :**
- `tea.Cmd` — déclencher des effets depuis Update
- Goroutines + channels pour les opérations longues non-bloquantes
- Retour de résultats asynchrones vers le modèle TUI

---

## Étape 6 — Snapshot ddev + polish

**Objectif :** Outil complet et utilisable au quotidien.

**À faire :**
- `ddev snapshot` automatique avant suppression d'un volume `RISKY`
- Progress bar / spinner pendant les opérations
- Résumé de l'espace libéré en fin de session

**Concepts Go nouveaux :**
- `tea.Sequence` — enchaîner des commandes bubbletea
- Composants spinner/progress de la lib `bubbles`
- Gestion de processus longs avec feedback progressif

---

## Commandes cibles

```
docker-inspector status     # Vue d'ensemble (espace utilisé / récupérable)
docker-inspector analyze    # TUI : liste des ressources classées par risque
docker-inspector clean      # TUI : sélection + suppression interactive
```

---

## Contexte métier : pourquoi ce projet ?

`docker system df` remonte du "reclaimable" mais sans dire si c'est safe à supprimer.  
Ce projet croise les données Docker avec l'état ddev pour qualifier le risque avant toute action.

Exemple de sortie réelle ayant motivé le projet :
```
Images          91    31    28.13GB   17.6GB (62%)
Containers      51    20    417.6MB   8.291MB (1%)
Local Volumes   143   21    43.58GB   26.66GB (61%)
Build Cache     537    0    18.17GB   8.596kB
```
