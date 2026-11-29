<div align="right">
  <strong>Langue :</strong> <a href="Getting-Started">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Guide de Démarrage Rapide

Traitez et empilez votre première capture planétaire en moins de 3 minutes.

---

### Étape 1 : Lancement & Import de la vidéo

1. Lancez `CassiniFlow.Desktop`.
2. Glissez-déposez votre capture brute (ex : `Jupiter_2026-10-15_2210.ser`) dans la **File d'attente** à gauche, ou cliquez sur **Ajouter des fichiers**.
3. La première image s'affiche immédiatement dans la zone centrale de prévisualisation **AstroViewer**.

---

### Étape 2 : Choix du Mode de Traitement

Dans le panneau latéral droit des **Options de traitement**, choisissez votre mode :
* **Flux Direct Tout-en-Un** *(Recommandé)* : Pipeline complet en un seul clic—centre, débayérise, calibre la grille de points d'alignement et produit l'image empilée finale.
* **Prétraitement Seul** : Centre, recadre, débayérise et filtre par qualité, en exportant un fichier SER/FITS épuré.
* **Empilement Seul** : Exécute l'alignement multi-zones et l'empilement sur une séquence déjà stabilisée.

---

### Étape 3 : Centrage planétaire & Recadrage (Crop)

1. Dans la section **Centrage & Détection** :
   - Cochez **Centrer l'objet** : CassiniFlow détecte le limbe planétaire et calcule le centre de gravité (CoG) sub-pixel.
   - Cochez **Détection auto de la taille** ou entrez une boîte de découpe fixe (ex : `512 × 512` ou `640 × 640`).
2. Déplacez le curseur de sélection sous le visualiseur pour vérifier que le réticule jaune suit fidèlement la planète sur différentes trames.

> [!TIP]
> Recadrer une image de 1920×1080 à 512×512 réduit le volume de données de près de **88%**, ce qui accélère le calcul de l'inter-corrélation de la grille d'un facteur 5 à 10.

---

### Étape 4 : Débayérisation (Caméras couleur OSC)

Si votre caméra est équipée d'un capteur CMOS couleur capturant en flux RAW Bayer :
1. Activez **Débayériser**.
2. Sélectionnez la matrice de votre capteur (ex : `RGGB`, `BGGR`, `GBRG`, ou `GRBG`).
3. Choisissez l'algorithme d'interpolation :
   - **Bilinéaire** : Ultra rapide.
   - **HQ Linear** : Excellent compromis netteté / rapidité.
   - **Malvar-He-Cutler** : Recommandé pour préserver les fins contrastes (bandes nuageuses de Jupiter, anneaux de Saturne).

---

### Étape 5 : Paramètres d'Empilement Multi-Zones (Stacking)

1. Dans la section **Empilement & Alignement** :
   - Définissez la **Taille des tuiles d'alignement** (par défaut : `48 px`).
   - Indiquez les paliers d'empilement (ex : conserver les `15%`, `25%` et `50%` meilleures images).
   - Activez le **Drizzle** (`1.5×` ou `3.0×`) si vous souhaitez un sur-échantillonnage sub-pixel.
   - Cochez **Correction ADC** pour recaler automatiquement les couches chromatiques atmosphériques.

---

### Étape 6 : Lancement du traitement & Résultat

1. Cliquez sur **Démarrer le traitement**.
2. Suivez en temps réel la détection, la corrélation locale par tuile et l'empilement.
3. Une fois terminé, vos images maîtresses empilées (`.fits`, `.tif` ou `.png`) sont enregistrées dans le dossier de sortie avec leurs horodatages UTC préservés, prêtes pour la finition par ondelettes !
