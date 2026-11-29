<div align="right">
  <strong>Langue :</strong> <a href="Live-Stacking-Studio">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Live Stacking Studio *(Preview)*

Le **Live Stacking Studio** transforme CassiniFlow en une suite complète d'acquisition et d'analyse planétaire, lunaire et solaire en temps réel — multiplateforme (Windows & Linux), 100 % bilingue (FR/EN) et compatible *NightVision*.

> **Isolation & Sécurité UI** : L'onglet Live Stacking dispose d'un **viewer isolé** (distinct des aperçus de fichiers/masters hors-ligne) et **verrouille le changement de mode** tant que l'empilement en direct est actif afin d'éviter toute interruption accidentelle de session.

---

## 1. Sources Caméra & Entrées

- **SDKs Caméras Natifs** *(chargement dynamique optionnel si la bibliothèque constructeur est présente)* :
  - **ZWO ASI** (`ZwoAsiHardwareCameraDriver`)
  - **Player One**, **QHYCCD**, **ToupTek**, **SVBony**
  - Surveillance automatique du flux USB et reconnexion transparente en cas de micro-coupure.
- **ASCOM Alpaca Camera (REST Multiplateforme)** :
  - Client HTTP/JSON natif avec découverte UDP Alpaca et pilotage complet : exposition, gain, offset, binning, ROI, refroidissement TEC et lecture `ImageArray`.
- **Lecture Vidéo / SER Locale** :
  - Rejoue n'importe quelle capture `.ser`, `.avi` ou `.mp4` dans le pipeline temps réel pour tester ou démontrer un réglage.
- **Simulateur Synthétique de Caméra** *(désactivé par défaut ; activable dans Paramètres)* :
  - Simule dérive de monture, turbulence atmosphérique variable (*seeing*), bruit de lecture/thermique, vignettage et rotation planétaire.
- **Gestion Thermique & Profils de Capture** :
  - Consigne TEC, suivi de puissance du refroidisseur et sauvegarde/rappel rapide de profils par couple télescope/cible (Jupiter, Saturne, Lune, Soleil H-Alpha).

---

## 2. Analyse Temps Réel & Contrôles HUD

Toutes les métriques temps réel s'exécutent **sans allocation par frame** (`Span<T>` / `ArrayPool<T>`) :

- **Histogramme RGB & Luminance Live** (`256` bins, échelle linéaire ou logarithmique) :
  - Curseurs interactifs **Black / Mid / White**, **Auto-Stretch**, **Auto-WB** (*Gray-World* & *Planetary*) et **Surlignage Surexposition** (alerte rouge vif sur les pixels saturés).
- **Focus Assistant** (5 stratégies sélectionnables) :
  - `ContrastEdge`, `FourierDetail`, `HistogramRange`, `MultiStarFwhm` et `Bahtinov`, avec courbe temps réel et suivi du pic (`PeakScore`).
- **Seeing Monitor** :
  - Courbe glissante de qualité atmosphérique avec **seuil auto-adaptatif** et déclencheur booléen `ShouldRecordFrame` pour l'enregistrement SER sélectif.
- **Indicateur Visuel ADC** :
  - Mesure en direct de la dispersion chromatique R/G/B (`DxR`, `DyR`, `DxB`, `DyB`, angle et amplitude) pour ajuster les prismes de l'ADC physique.
- **Outils Viewer & Display FX** *(non-destructifs)* :
  - Sélection ROI à la souris & **Auto-ROI Tracking** (centrage automatique sur le centroïde pour maximiser le débit FPS).
  - **Inspecteur de Pixels** temps réel (ADU 8/16-bit par canal + moyenne $3\times3$ / $5\times5$).
  - **Réticules & Collimation**, **Drift Graph** $(\Delta X, \Delta Y)$, isolation de canaux, mode **Négatif**, **Flip H/V**, rotation $90^\circ/180^\circ/270^\circ$ et superposition **Ghosted Image**.

---

## 3. Calibration Live & Améliorations Non-Destructives

- **Calibration Live** :
  - Capture 1-clic de $N$ frames **Master Dark** ou **Master Flat**, suppression des pixels chauds/froids et réduction du **Banding CMOS** horizontal/vertical.
- **Améliorations d'Affichage Non-Destructives** :
  - **Filtre Bilatéral** rapide préservant les contours, **Déconvolution** légère sur luminance (*Richardson-Lucy* / *Wiener*) et colorisation **Solaire H-Alpha** — appliqués uniquement au buffer d'affichage sans jamais altérer les données brutes ni l'enregistrement SER.

---

## 4. Capture SER Avancée

- **Limites & Séquences Multi-Captures** : modes `Unlimited`, `FrameLimited` ou `TimeLimited`, et enchaînement automatique de $N$ captures avec pause inter-capture configurable.
- **Déclenchement par Seeing Monitor** : mise en pause/reprise automatique de l'écriture SER selon `ShouldRecordFrame`.
- **Nommage Horodaté Standard & Sidecar** : génération automatique au format `YYYY-MM-DD-HHMM_S-Cible`, fichier `.CameraSettings.txt` et sauvegarde d'urgence `EmergencySave()` à la fermeture.

---

## 5. Automatisation Observatoire

Activez les simulateurs matériels dans **Paramètres** pour tester l'ensemble de l'automatisation hors-ligne :

- **Monture, Focuser & Roue à Filtres** : pilotes **ASCOM Alpaca REST** multiplateformes + support natif **ZWO EFW** + simulateurs complets.
- **Feature Tracking** : boucle fermée de suivi de limbe ou corrélation de surface envoyant des impulsions *PulseGuide* à la monture.
- **Autofocus Courbe en V** : balayage motorisé du focuser couplé au `LiveFocusAssistantService` (régression hyperbolique) pour trouver le meilleur point de mise au point.
- **Séquenceur Planétaire** : enchaînement automatisé multi-filtres (`L-R-G-B`, `R-G-B-IR-CH4`) avec compensation de mise au point par filtre et nommage UTC unifié.
- **Mosaïque Lunaire / Solaire** : grille de tuiles avec recouvrement configurable, guidage visuel, déplacement automatisé de la monture et suivi d'acquisition par panneau.
