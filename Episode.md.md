# 🎞️ Module Episode

La classe `Episode` gère les flux individuels, les vérifications de santé des liens et le téléchargement via `yt-dlp`[cite: 3].

## Utilisation

```python
from YoitsuWrap.Episode import Episode

episodes = Episode.search_by_name(
    title="Spice And Wolf",
    saison="remake2024",
    version="vostfr",
    config=config
)

ep = episodes[0]
print("Numéro :", ep.get_episode_number())
print("Lien vidéo :", ep.get_link())
print("Source API :", ep.get_source())

# Vérifier la santé du flux sans télécharger
is_valid = Episode.check_vid_health(ep.get_link())

# Télécharger l'épisode (au format .mp4)
ep.download_episode()
```