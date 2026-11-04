<div align="right">
  <strong>Langue :</strong> <a href="Home">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

<div align="center">

# Bienvenue sur le Wiki de CassiniFlow

![Logo CassiniFlow](images/cassiniflow_logo_full.png)

**Moteur de prétraitement astronomique haute performance pour l'imagerie planétaire, lunaire et solaire (*lucky imaging*)**

[![Licence : MIT](https://img.shields.io/badge/Licence-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Plateforme : Windows & Linux](https://img.shields.io/badge/Plateforme-Windows%20%7C%20Linux-brightgreen.svg)]()
[![Runtime : .NET 10](https://img.shields.io/badge/Runtime-.NET%2010%20%2F%20C%23%2014-purple.svg)]()

</div>

---

### Qu'est-ce que CassiniFlow ?

**CassiniFlow** est un logiciel moderne, rapide et multiplateforme dédié au *lucky imaging* astronomique. Lors de la capture de planètes (Jupiter, Saturne, Mars, Vénus) ou de disques lunaires et solaires, la turbulence atmosphérique (*seeing*) déforme les images et les dérives de monture déplacent la cible dans le champ.

CassiniFlow analyse vos fichiers bruts (vidéos volumineuses, rafales SER/FITS) pour les préparer dans les meilleures conditions avant l'étape d'empilement (*stacking*) sous **AutoStakkert!**, **Registax** ou **Siril** :
- 🎯 **Centrage et stabilisation planétaire** : Détecte le limbe planétaire ou le disque, calcule le centre de gravité (CoG) sub-pixel et recentre chaque image.
- 📐 **Recadrage dynamique (Crop)** : Réduit drastiquement le volume de données (ex : passage d'un capteur plein champ 4K/1080p à une boîte de 512×512 ou 800×800 pixels centrée sur la planète).
- 🏆 **Tri par qualité atmosphérique (Seeing)** : Évalue la netteté par gradient et variance laplacienne, pour ne conserver que les $K$\% meilleures images.
- 🌈 **Débayérisation rapide et haute qualité** : Prise en charge des matrices RGGB, BGGR, GBRG et GRBG via les algorithmes Bilinéaire, Haute Qualité Linéaire et Malvar-He-Cutler.
- ⏱️ **Intégration WinJUPOS** : Préserve les horodatages UTC précis à la milliseconde dans le format SER et génère automatiquement les noms de fichiers normés pour la dé-rotation planétaire.
- ⚡ **Empreinte mémoire ultra-faible** : Grâce à l'algorithme *Single-Pass Bounded Top-K Min-Heap*, l'utilisation de la RAM reste sous **900 Mo**, même sur des captures brutes SER de plus de 50 Go.

---

### Chaîne de traitement type

```mermaid
flowchart LR
    A["Capture brute<br/>(SER, FITS, AVI, MP4)"] --> B["Prétraitement CassiniFlow<br/>(Centrage, Débayérisation, Tri Top-K, Crop)"]
    B --> C["Fichier optimisé SER / FITS"]
    C --> D["Empilement<br/>(AutoStakkert!, Siril)"]
    D --> E["Dé-rotation<br/>(WinJUPOS)"]
    E --> F["Oondelettes & Finition<br/>(Registax Wavelets, PixInsight, AstroSurface)"]
```

---

### Navigation Rapide

| Sujet | Description |
| :--- | :--- |
| **[Installation & Prérequis](Installation-and-Requirements-FR)** | Systèmes d'exploitation supportés (Windows, Linux, WSL2), dépendances et runtime. |
| **[Guide de Démarrage Rapide](Getting-Started-FR)** | Prétraiter son premier fichier SER en 3 minutes. |
| **[Formats Supportés](Supported-Formats-FR)** | SER 8/16-bit, FITS mono/couleur, AVI, MP4, séquences d'images. |
| **[Vue d'Ensemble de l'UI](GUI-Overview-FR)** | Découverte de l'interface Avalonia et du visualiseur temps réel AstroViewer. |
| **[Centrage & Recadrage](Centering-and-Cropping-FR)** | Détection de limbe, estimation automatique du diamètre et recadrage centré. |
| **[Débayérisation RAW](Debayering-Guide-FR)** | Démosaïçage couleur et comparatif des algorithmes. |
| **[Tri & Qualité de Seeing](Quality-Grading-FR)** | Algorithmes d'estimation de netteté et sélection par tas borné. |
| **[Calibration](Calibration-FR)** | Soustraction de Master Dark, division Master Flat et correction des pixels chauds. |
| **[Intégration WinJUPOS](WinJUPOS-Integration-FR)** | Préservation des horodatages UTC et conventions de nommage astronomique. |
| **[Référence Ligne de Commande](CLI-Reference-FR)** | Automatisation en script et options en mode sans tête (headless). |
| **[Dépannage & FAQ](Troubleshooting-FR)** | Résolution des pannes courantes sous Windows et Linux. |
| **[Architecture Hexagonale](Hexagonal-Architecture-FR)** | Guide développeur : DDD, découpage en ports/adaptateurs et zéro-allocation. |

