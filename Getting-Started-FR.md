<div align="right">
  <strong>Langue :</strong> <a href="Getting-Started">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Guide de Démarrage Rapide

Prétraitez votre première capture planétaire en moins de 3 minutes.

---

### Étape 1 : Lancement & Import de la vidéo

1. Lancez `CassiniFlow.Desktop`.
2. Glissez-déposez votre capture brute (ex : `Jupiter_2026-10-15_2210.ser`) dans la **File d'attente** à gauche, ou cliquez sur **Ajouter des fichiers**.
3. La première image s'affiche immédiatement dans la zone centrale de prévisualisation **AstroViewer**.

---

### Étape 2 : Centrage planétaire & Recadrage (Crop)

1. Dans le panneau latéral droit des **Options de traitement** :
   - Cochez **Centrer l'objet** : CassiniFlow détecte le limbe planétaire et calcule le centre de gravité (CoG) sub-pixel.
   - Cochez **Détection auto de la taille** ou entrez une boîte de découpe fixe (ex : `512 × 512` ou `640 × 640`).
2. Déplacez le curseur de sélection d'image sous le visualiseur pour vérifier que le réticule jaune suit fidèlement la planète sur différentes trames.

> [!TIP]
> Recadrer une image de 1920×1080 à 512×512 réduit le poids du fichier final de près de **88%**, ce qui accélère la pose des points d'alignement et le calcul sous AutoStakkert! d'un facteur 5 à 10.

---

### Étape 3 : Débayérisation (Caméras couleur OSC)

Si votre caméra est équipée d'un capteur CMOS couleur capturant en flux RAW Bayer :
1. Activez **Débayériser**.
2. Sélectionnez la matrice de votre capteur (ex : `RGGB`, `BGGR`, `GBRG`, ou `GRBG`).
3. Choisissez l'algorithme d'interpolation :
   - **Bilinéaire** : Ultra rapide.
   - **HQ Linear** : Excellent compromis netteté / temps de calcul.
   - **Malvar-He-Cutler** : Recommandé pour préserver les fins contrastes (bandes nuageuses de Jupiter, division de Cassini sur Saturne).

---

### Étape 4 : Tri de qualité (Seeing atmosphérique)

1. Cochez **Tri par qualité**.
2. Définissez la règle de conservation :
   - **Pourcentage** : ex. Conserver les **25%** ou **30%** d'images les plus nettes.
   - **Nombre fixe** : ex. Conserver les **1 500 meilleures images**.
3. Algorithme : Sélectionnez `Gradient Sharpness` (idéal pour le planétaire et le lunaire).

---

### Étape 5 : Lancement du traitement

1. Choisissez le format de sortie (recommandé : `SER`).
2. Indiquez le dossier de destination.
3. Cliquez sur **Démarrer le traitement**.
4. Suivez la progression en direct (taux d'images par seconde, temps restant, consommation mémoire).

Une fois le traitement terminé, importez directement le fichier SER obtenu dans **AutoStakkert!** ou **Siril** pour réaliser l'empilement !

