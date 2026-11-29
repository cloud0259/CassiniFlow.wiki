<div align="right">
  <strong>Langue :</strong> <a href="GUI-Overview">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Vue d'Ensemble de l'Interface Graphique (Desktop)

L'interface de CassiniFlow est conçue avec **Avalonia UI 12.1.5** et le pattern **MVVM**. Elle offre un affichage fluide, trois thèmes natifs (`DeepSpaceDark`, `CleanLabLight`, `NightVision`), des menus dynamiques et un bilinguisme direct Français / Anglais.

![Interface CassiniFlow](images/cassiniflow_screen_dark.png)

---

### Organisation de l'Écran

L'écran principal s'articule autour de quatre zones de travail :

```text
┌─────────────────┬──────────────────────────────────┬────────────────────────┐
│ 1. File d'Attente│      2. Visualiseur Central      │ 3. Options Traitement  │
│                 │                                  │                        │
│ - Fichiers      │ - Affichage avec Zoom / Pan      │ - Centrage & Crop      │
│ - Mode Batch/Join│ - Réticule de centrage CoG       │ - Débayérisation       │
│ - Infos Fichier │ - Boîte de recadrage interactive │ - Tri par Qualité      │
│                 │ - Curseur de défilement temporel │ - Calibration & Export │
├─────────────────┴──────────────────────────────────┴────────────────────────┤
│                       4. Barre de Progression & Télémétrie                  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 1. File d'Attente des Fichiers (Panneau Gauche)

* **Glisser-Déposer** : Déposez directement vos fichiers ou dossiers dans la liste.
* **Modes de traitement** :
  * **Mode Lot (Batch)** : Chaque fichier d'entrée produit son propre fichier optimisé en sortie.
  * **Mode Fusion (Join)** : Plusieurs vidéos consécutives (par exemple des enregistrements fractionnés par le logiciel de capture) sont fusionnées chronologiquement en un unique fichier SER.
* **Inspecteur de métadonnées** : Affiche les dimensions, le nombre total d'images, le FPS et la durée d'enregistrement.

---

### 2. Visualiseur Central (AstroViewer)

Le contrôle `AstroViewerControl` est accéléré par le GPU et adapté à l'astronomie :
* **Navigation interactive** :
  * **Zoom** : Molette de la souris ou pincement tactile.
  * **Panoramique (Pan)** : Clic et glisser pour déplacer l'image.
  * **Échelle 1:1** : Bouton d'accès direct pour contrôler la netteté au pixel près.
* **Réticules et repères** :
  * **Croix jaune** : Position exacte calculée du Centre de Gravité (CoG).
  * **Cadre vert** : Zone de recadrage (*Crop Box*) appliquée en temps réel.
* **Curseur temporel** : Déplacez-vous instantanément dans la vidéo sans latence.

---

### 3. Panneau des Options de Traitement (Panneau Droit)

Organisé en volets dépliables :
1. **Centrage & Détection** : Seuil de détection de la planète, rejet des images surexposées, calcul automatique du diamètre.
2. **Recadrage (Crop)** : Dimensions de découpe ($L \times H$), décalages manuels d'axes ($X, Y$).
3. **Débayérisation** : Choix de la matrice (RGGB, BGGR, GBRG, GRBG) et de l'algorithme (Bilinéaire, HQ Linear, Malvar-He-Cutler).
4. **Tri de qualité (Seeing)** : Pourcentage ou nombre d'images à conserver, choix de la métrique.
5. **Calibration** : Master Dark, Master Flat, élimination des pixels chauds (*Hot Pixels*).
6. **Exportation** : Format cible (SER, FITS, AVI...), nommage astronomique horodaté (`YYYY-MM-DD-HHMM_S-Cible`), dossier de sortie.

---

### 4. Modes de Travail, Menus Dynamiques & Paramètres Unifiés

* **4 Modes de Travail** dans la barre supérieure :
  1. **Flux Direct (Tout-en-Un)**
  2. **Prétraitement Seul**
  3. **Empilement Seul**
  4. **Live Stacking *(preview)*** — dispose d'un **viewer live isolé** (distinct des aperçus de fichiers/masters hors-ligne) et **verrouille le changement d'onglet** tant que l'empilement en direct est actif.
* **Menus Principaux Sensibles à l'État** : Les entrées *Fichier*, *Aperçu* et *Actions* s'adaptent automatiquement au mode actif et désactivent les actions incompatibles avec l'état courant.
* **Boîte de Paramètres Unifiée** : Permet de régler le thème (`DeepSpaceDark`, `CleanLabLight`, `NightVision`), la langue (`FR` / `EN`) et l'affichage des simulateurs matériels (désactivés par défaut).

---

### 5. Barre Inférieure de Télémétrie

Pendant l'exécution, vous suivez en direct :
* La cadence de calcul en **images par seconde (FPS)**.
* Le pourcentage d'avancement et le temps restant estimé.
* La mémoire vive (RAM) allouée et la charge processeur (CPU).

