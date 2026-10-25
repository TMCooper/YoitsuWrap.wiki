# ⚡ AnimeSama API

L'API REST **AnimeSamaAPI** permet de rechercher, récupérer et accéder aux informations d'animes et de scans depuis *anime-sama.org*[cite: 1].

## 📡 Endpoints principaux

| Méthode | Route | Description |
|---|---|---|
| `GET` | `/` | Route de test de l'API |
| `GET` | `/api/getAllAnime` | Récupère et met en cache tout le catalogue (~4000+ animes) |
| `GET` | `/api/loadBaseAnimeData` | Charge la base de données locale (`AnimeInfo.json`) |
| `GET` | `/api/getSerchAnime` | Recherche floue d'anime avec scoring (paramètre `q`, `l`) |
| `GET` | `/api/getInfoAnime` | Récupère toutes les saisons d'un anime (paramètre `q`) |
| `GET` | `/api/getSpecificAnime` | Récupère une saison spécifique (paramètre `q`, `s`, `v`) |
| `GET` | `/api/getAnimeLink` | Extrait les liens de streaming directs (paramètre `n`, `s`, `v`) |
| `GET` | `/api/getAnimeSamaURL` | Renvoie le domaine actif de la plateforme source |
| `GET` | `/api/getScanHashmap` | Récupère les métadonnées et chapitres d'un scan (paramètre `n`) |
| `GET` | `/api/getScanLink` | Extrait les liens d'images d'un chapitre (paramètre `n`, `c`) |

> *Pour plus de détails techniques sur les payloads JSON renvoyés, référez-vous au README initial du module AnimeSama.*