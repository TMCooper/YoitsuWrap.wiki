# 🏗️ Architecture & Multi-Sources

L'architecture de **YoitsuWrap** repose sur une structure orientée objet modulaire, conçue pour s'interfacer de manière transparente avec plusieurs fournisseurs d'APIs compatibles (comme *AnimeSamaApi* et *VoirAnime_API*).

---

## 🌐 Le Système Multi-Sources

Le plus grand atout de YoitsuWrap est sa capacité à gérer la **redondance**.

> *Si un lien ou un contenu (épisode, scan) venait à manquer ou à être bloqué sur une source principale, le wrapper est capable de basculer intelligemment sur une source secondaire configurée.*

Les APIs distantes doivent implémenter des routes standardisées (comme `/api/getAnimeLink`, `/api/getSerchAnime`, etc.) pour que YoitsuWrap puisse les interroger uniformément.

---

## 📂 Organisation des Dossiers de Sortie

Lorsque vous lances des téléchargements via le wrapper, les fichiers sont automatiquement structurés et classés sur votre disque selon l'arborescence suivante :

```text
<PATH>/
└── Anime/
    └── <Titre de l'oeuvre>/
        ├── <Saison>/                  # Ex: 1, 2, remake2024, film, oav...
        │   └── <Version>/             # Ex: vostfr, vf
        │       ├── 1.mp4
        │       ├── 2.mp4
        │       └── ...
        └── Scans/
            ├── Chapitre 1/
            │   ├── page_1.jpg
            │   ├── page_2.jpg
            │   └── ...
            └── Chapitre 2/
                └── ...
```

---

## ⚙️ Flux d'exécution général

1. **Initialisation (`Config`)** : Le wrapper vérifie la santé (`/status`) des APIs renseignées et établit la connexion.
2. **Recherche (`Anime` / `Scan`)** : Le terme recherché traverse l'algorithme de correspondance floue de l'API pour récupérer les métadonnées de l'œuvre.
3. **Résolution (`Episode` / `Chapter`)** : Extraction des liens de streaming (via des résolveurs HTTP-only ou `yt-dlp`) ou des liens d'images de scans.
4. **Téléchargement multithreadé** : Les fichiers sont récupérés en parallèle selon les limites de workers configurées.