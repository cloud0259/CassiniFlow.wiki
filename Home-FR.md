<div align="right">
  <strong>Langue :</strong> <a href="Home">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

<div align="center">

# Bienvenue sur le Wiki de CassiniFlow

![Logo CassiniFlow](images/cassiniflow_logo_full.png)

**Suite complète de prétraitement et d'empilement multi-zones pour l'imagerie planétaire, lunaire et solaire (*lucky imaging*)**

[![Licence : MIT](https://img.shields.io/badge/Licence-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Plateforme : Windows & Linux](https://img.shields.io/badge/Plateforme-Windows%20%7C%20Linux-brightgreen.svg)]()
[![Runtime : .NET 10](https://img.shields.io/badge/Runtime-.NET%2010%20%2F%20C%23%2014-purple.svg)]()

</div>

---

### Qu'est-ce que CassiniFlow ?

**CassiniFlow** est une suite logicielle astronomique moderne, ultra-rapide et multiplateforme dédiée au *lucky imaging*. Lors de la capture de planètes (Jupiter, Saturne, Mars, Vénus) ou de disques lunaires et solaires, la turbulence atmosphérique (*seeing*) déforme les images et les dérives de monture déplacent la cible dans le champ.

CassiniFlow prend en charge l'intégralité de la chaîne de traitement, de la vidéo brute jusqu'à l'image finale empilée à haute résolution :

- 🥞 **Moteur d'empilement natif multi-zones** : Génération automatique de grilles de points d'alignement (AP), compensation locale de la turbulence atmosphérique et sommation haute résolution.
- 🎯 **Centrage et stabilisation planétaire** : Détection automatique du limbe planétaire, calcul du centre de gravité (CoG) sub-pixel et stabilisation du disque ou de la surface.
- 📐 **Recadrage dynamique (Crop)** : Réduit drastiquement le volume de données (ex : passage d'un capteur plein champ 4K/1080p à une boîte de 512×512 centrée sur la planète).
- 🏆 **Tri par qualité atmosphérique (Seeing)** : Évalue la netteté par gradient et variance laplacienne, pour ne retenir que les $K$\% meilleures images.
- 🔍 **Drizzle & Restauration** : Support natif du Drizzle 1.5× et 3.0×, correction de la dispersion atmosphérique (ADC logiciel) et micro-accentuation.
- 🌈 **Débayérisation rapide et haute qualité** : Prise en charge des matrices RGGB, BGGR, GBRG et GRBG via les algorithmes Bilinéaire, Haute Qualité Linéaire et Malvar-He-Cutler.
- 🎥 **Live Stacking Studio *(Preview)*** : Acquisition et empilement planétaire en temps réel avec pilotes natifs (ZWO ASI, Player One, QHYCCD, ToupTek, SVBony), **ASCOM Alpaca REST** multiplateforme, histogramme RGB live, Focus Assistant (5 stratégies), Seeing Monitor, indicateur ADC et automatisation observatoire.
- ⏱️ **Horodatage & Nommage Standard** : Préservation des horodatages UTC à la milliseconde près dans le format SER v3, sidecar `.CameraSettings.txt` et nommage `YYYY-MM-DD-HHMM_S-Cible`.
- ⚡ **Empreinte mémoire ultra-faible** : Grâce au streaming par tas-min borné (*Single-Pass Bounded Top-K Min-Heap*), la RAM reste sous **900 Mo**, même sur des captures brutes SER de plus de 50 Go.

---

### Quatre Modes de Traitement Dédiés

```mermaid
flowchart TD
    Raw["Capture brute (SER, FITS, AVI, MP4)"]
    Cam["Caméra Live / ASCOM Alpaca / Vidéo / Simulateur"]

    subgraph CassiniFlow["Pipeline CassiniFlow"]
        direction TB
        mode1["Mode 1 : Flux Direct Tout-en-Un<br/>(Calibration ➔ Centrage ➔ Débayérisation ➔ Empilement Multi-Zones AP)"]
        mode2["Mode 2 : Prétraitement Seul<br/>(Centrage ➔ Débayérisation ➔ Tri Qualité ➔ Export SER/FITS propre)"]
        mode3["Mode 3 : Empilement Seul<br/>(Grille AP ➔ Alignement local ➔ Dérotation Alt-Az 2D ➔ Drizzle ➔ Master empilé)"]
        mode4["Mode 4 : Live Stacking Studio (Preview)<br/>(Calibration Live ➔ HUD Focus/Seeing/ADC ➔ Empilement & Capture SER)"]
    end

    Raw --> mode1 --> Master["Image Finale Empilée (FITS / TIFF / PNG)"]
    Raw --> mode2 --> CleanSER["Séquence SER / FITS Optimisée"]
    CleanSER --> mode3 --> Master
    Cam --> mode4 --> LiveOut["Master Live & SER horodaté + .CameraSettings.txt"]
```

---

### Navigation Rapide

| Sujet | Description |
| :--- | :--- |
| **[Installation & Prérequis](Installation-and-Requirements-FR)** | Systèmes supportés (Windows, Linux, WSL2), dépendances et runtime .NET 10. |
| **[Guide de Démarrage Rapide](Getting-Started-FR)** | Prétraiter et empiler votre première capture en 3 minutes. |
| **[Formats Supportés](Supported-Formats-FR)** | SER 8/16-bit, FITS mono/couleur, AVI, MP4, séquences d'images. |
| **[Vue d'Ensemble de l'UI](GUI-Overview-FR)** | Interface Avalonia 12.1.5, menus dynamiques et visualiseur AstroViewer. |
| **[Live Stacking Studio (Preview)](Live-Stacking-Studio-FR)** | Caméras temps réel, ASCOM Alpaca, HUD Focus/Seeing/ADC et automatisation observatoire. |
| **[Empilement Multi-Zones](Multi-Zone-Stacking-FR)** | Points d'alignement (AP), recalage local, dérotation Alt-Az 2D, Drizzle et paliers multiples. |
| **[Centrage & Recadrage](Centering-and-Cropping-FR)** | Détection de limbe, estimation du diamètre et recadrage centré. |
| **[Débayérisation RAW](Debayering-Guide-FR)** | Démosaïçage couleur et comparatif des algorithmes. |
| **[Tri & Qualité de Seeing](Quality-Grading-FR)** | Algorithmes d'estimation de netteté et sélection par tas borné. |
| **[Calibration](Calibration-FR)** | Soustraction de Master Dark, division Master Flat et pixels chauds. |
| **[Horodatage & Nommage Standard](Timestamp-and-Export-Naming-FR)** | Préservation des horodatages UTC, `.CameraSettings.txt` et conventions de nommage. |
| **[Référence Ligne de Commande](CLI-Reference-FR)** | Automatisation en script et options en mode sans tête (headless). |
| **[Dépannage & FAQ](Troubleshooting-FR)** | Résolution des pannes courantes sous Windows et Linux. |
| **[Architecture Hexagonale](Hexagonal-Architecture-FR)** | Guide développeur : DDD, découpage en ports/adaptateurs et zéro-allocation. |
