# ⚡ VoirAnime API

**VoirAnime_API** est une API asynchrone ultra-rapide conçue pour extraire le catalogue et les liens vidéo de *VoirAnime*[cite: 2]. 

Elle est **100% compatible avec l'architecture d'AnimeSamaApi** et s'intègre de manière transparente dans **YoitsuWrap**[cite: 2].

## 📡 Routes compatibles YoitsuWrap (`/api/...`)

| Méthode | Route | Description |
|---|---|---|
| `GET` | `/api/status` | Statut de l'API |
| `GET` | `/api/loadBaseAnimeData` | Charge la liste globale (avec couvertures `cover`) |
| `GET` | `/api/getAllAnime` | Déclenche ou recharge le catalogue (`r=True`) |
| `GET` | `/api/getSerchAnime` | Recherche floue (RapidFuzz) |
| `GET` | `/api/getInfoAnime` | Liste les saisons et initialise le wrapper |
| `GET` | `/api/getSpecificAnime` | Récupère la saison et la version linguistique voulue |
| `GET` | `/api/getAnimeLink` | Retourne les flux vidéo directs (`.m3u8` / `.mp4`) |
| `GET` | `/api/getScanHashmap` | Sécurité pour le wrapper (renvoie les structures de base) |
| `GET` | `/api/getScanLink` | Sécurité pour le wrapper |

## 🔗 Routes Historiques VoirAnime
L'API conserve aussi sa propre suite de routes natives (ex: `/catalog`, `/anime/search`, `/resolve?embed_url=...`) pour un usage direct hors wrapper[cite: 2].