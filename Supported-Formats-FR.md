<div align="right">
  <strong>Langue :</strong> <a href="Supported-Formats">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Formats de Fichiers & Codecs Supportés

CassiniFlow intègre ses propres encodeurs et décodeurs haute performance pour les formats d'astronomie, couplés aux moteurs OpenCV et FFmpeg.

---

### Formats d'Entrée (Lecture)

| Format | Extension | Profondeur | Mode Couleur | Métadonnées & Détails |
| :--- | :--- | :--- | :--- | :--- |
| **SER (Lucam Recorder)** | `.ser` | 8-bit, 16-bit | Mono, Bayer RAW, RGB | Lecteur de streaming haute performance. Lecture complète des en-têtes et des horodatages UTC par trame (*trailer timestamps*). |
| **FITS** | `.fits`, `.fit` | 8-bit, 16-bit, 32-bit | Mono, Cube Couleur 3D | Format standard astronomique avec parsing des mots-clés d'en-tête (DATE-OBS, EXPTIME, TELESCOP, INSTRUME). |
| **AVI (Astro & Universel)** | `.avi` | 8-bit | Mono, RAW8, RGB24, YUV | Décodage natif via OpenCV. Compatible avec les flux vidéo astronomiques non compressés. |
| **MP4 / MOV / MKV** | `.mp4`, `.mov`, `.mkv` | 8-bit | Couleur (YUV420p) | Décodé via OpenCV avec bascule sur FFmpeg. Idéal pour les vidéos planétaires capturées sur smartphone. |
| **Séquences d'images** | `.bmp`, `.png`, `.tif` | 8-bit, 16-bit | Mono, RGB | Poses uniques ou dossiers de séquences d'images. |

---

### Formats de Sortie (Export)

| Format | Extension | Usage Recommandé | Spécificités |
| :--- | :--- | :--- | :--- |
| **SER** *(Recommandé)* | `.ser` | Empilement natif CassiniFlow & Prétraitement | **Sans perte**. Conserve les horodatages UTC exacts à la milliseconde. Le format roi en lucky imaging. |
| **FITS** | `.fits` | Empilement scientifique, photométrie | Standard astronomique 16-bit. |
| **AVI** | `.avi` | Compatibilité avec anciens outils | Format DIB non compressé. Attention à la limite standard de 2 à 4 Go du conteneur AVI. |
| **MP4** | `.mp4` | Partage web, réseaux sociaux | Compression vidéo H.264. |
| **BMP / PNG / TIFF** | `.png`, `.tif` | Export d'images individuelles, contrôle | Support complet du 16-bit en TIFF. |

---

### L'Importance du Format SER et des Timestamps UTC

Le format SER est le standard absolu en imagerie planétaire haute vitesse : il évite tout artefact de compression vidéo et conserve la trace temporelle précise de chaque trame.

CassiniFlow :
1. Lit chaque horodatage d'origine à la milliseconde près.
2. Réindexe les horodatages lors du filtrage par qualité ou du rejet des trames floues.
3. Calcule l'instant moyen d'observation UTC précis pour le nommage astronomique horodaté et les calculs d'éphémérides.

