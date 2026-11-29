<div align="right">
  <strong>Langue :</strong> <a href="Multi-Zone-Stacking">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Moteur d'Empilement Multi-Zones (Stacking)

CassiniFlow intègre un moteur d'**empilement multi-zones natif** haute performance capable de corriger les déformations locales de la turbulence atmosphérique sur l'ensemble du disque planétaire ou de la surface lunaire/solaire.

---

### Fonctionnement de l'Alignement Multi-Zones

La turbulence atmosphérique (*seeing*) n'affecte pas l'image de manière homogène : un bord de Jupiter ou un cratère lunaire peut être parfaitement net tandis que le côté opposé est déformé par une ondulation thermique.

CassiniFlow découpe l'image en une matrice de **Points d'Alignement (Alignment Points - AP)** :

```mermaid
flowchart TD
    Video["Séquence Vidéo / SER"] --> RefSel["Sélection Trame de Référence<br/>(Auto plus nette ou Double-Stack)"]
    RefSel --> APGrid["Génération de la Grille de Points d'Alignement<br/>(Grille multi-échelle, seuil de luminosité, élagage)"]
    APGrid --> LocalCorr["Inter-corrélation Locale Sub-Pixel<br/>(Calcul du vecteur de décalage dx, dy par zone)"]
    LocalCorr --> WeightedSum["Sommation & Fusion Pondérée des APs<br/>(Adoucissement des jonctions par feathering)"]
    WeightedSum --> Enhancements["Restoration & Finition<br/>(Drizzle 1.5x/3x, Correction ADC, Netteté)"]
    Enhancements --> MasterOut["Image Finale Empilée (FITS / TIFF / PNG)"]
```

---

### Principales Fonctionnalités du Moteur

#### 1. Grille de Points d'Alignement (AP)
* **Grille Multi-Échelle** : Positionne des zones plus fines sur les détails contrastés (festons joviens, rainures lunaires) et des zones plus larges sur les surfaces planes.
* **Taille des Tuiles** : Dimension configurable (ex : 24, 48, 104 pixels).
* **Élagage Automatique (*Pruning*)** : Écarte automatiquement les tuiles positionnées sur le fond de ciel noir pour concentrer la puissance de calcul uniquement sur la planète.
* **Seuil Minimal de Luminosité** : Évite de placer des repères sur le bruit de fond.

#### 2. Trame de Référence & Double Stack
* **Référence Automatique** : Analyse la séquence pour isoler la trame la plus nette et contrastée.
* **Double Stack de Référence** : Empile au préalable les 5 à 15 meilleures images pour fabriquer une référence synthétique exempte de bruit de lecture, ce qui décuple la précision du calage sub-pixel sur les cibles peu lumineuses.

#### 3. Robustesse au Bruit (SNR)
* Ajustable de **1 (Signal fort / cibles lumineuses)** à **8 (Signal très faible / fort bruit de capteur)**.
* Applique un filtrage passe-bande gaussien localisé avant l'inter-corrélation pour empêcher les repères de se caler sur le bruit thermique.

#### 4. Paliers d'Empilement Multiples (Multi-Tier)
Générez plusieurs versions d'empilement en un seul passage sans relire la vidéo :
* **Par Pourcentage** : ex. `10%`, `25%`, `50%`.
* **Par Nombre d'Images** : ex. `250`, `500`, `1 000` images.
CassiniFlow exporte chaque palier dans un fichier maître 16-bit distinct pour vous permettre de comparer le rapport signal/bruit optimal.

#### 5. Traitements Post-Empilement & Dérotation de Champ Alt-Az 2D
* **Dérotation de Champ Alt-Az 2D (`FieldDerotationEngine`)** : Pour les montures azimutales / Dobson, calcule la variation exacte de l'angle parallactique $q(t) - q(t_{\text{ref}})$ à partir de la latitude du lieu, de la hauteur et de l'azimut de la cible et de la parité miroir optique afin de compenser la rotation de champ 2D sur la séquence. *(Note : la dérotation de champ 2D corrige la rotation due à la monture, et non la rotation propre 3D du globe planétaire.)*
* **Facteur Drizzle** : Sur-échantillonnage 1.5× et 3.0× pour récupérer les détails haute fréquence lorsque le capteur sous-échantillonne le pouvoir séparateur du télescope.
* **Correction ADC (Dispersion Atmosphérique)** : Recale automatiquement les canaux Rouge et Bleu sur le Vert pour faire disparaître les liserés atmosphériques irisés.
* **Accentuation & Adoucissement (*Feathering*)** : Applique une accentuation fine tout en lissant les transitions entre tuiles pour éviter tout effet de quadrillage sur l'image finale.

