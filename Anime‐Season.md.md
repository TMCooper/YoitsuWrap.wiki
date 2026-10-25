# 🎬 Modules Anime & Season

## `Anime`

Point d'entrée principal pour manipuler une œuvre globale (épisodes et scans).

```python
from YoitsuWrap.Anime import Anime

# Recherche par nom
frieren = Anime.search_by_name(title="Frieren", config=config, version="vostfr")

print(frieren.get_title())
print(frieren.get_cover())
print(frieren.get_link())

# Téléchargements
frieren.download_all(max_seasons_workers=1, max_workers=2, chapter_workers=2)  # Tout télécharger
frieren.download_anime(season="1", max_workers=2)                             # Saison spécifique
frieren.download_scan(images_workers=4, max_workers=2)                        # Scans associés
```

---

## `Season`

Permet de manipuler et cibler une saison en particulier.

```python
from YoitsuWrap.Season import Season

saison = Season.search_by_name(
    title="Spice And Wolf",
    saison="remake2024",
    version="vostfr",
    config=config
)

print(f"Épisodes disponibles : {saison.get_episodes_numbers()}")
saison.download_season(max_workers=2)
```