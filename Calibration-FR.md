<div align="right">
  <strong>Langue :</strong> <a href="Calibration">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Calibration Astronomique (Darks, Flats & Pixels Chauds)

À fort gain, les capteurs planétaires CMOS génèrent du bruit thermique (courant d'obscurité), du bruit de motif fixe (*fixed pattern noise*) et révèlent les ombres de poussières présentes sur le verre protecteur du capteur ou la lentille de Barlow. CassiniFlow effectue cette calibration à la volée sur chaque image.

---

### Pipeline de Calibration

```mermaid
flowchart LR
    Raw["Trame Brute"] --> SubDark["- Master Dark<br/>(Bruit thermique)"]
    SubDark --> DivFlat["/ Master Flat<br/>(Vignetage & Poussières)"]
    DivFlat --> HotPix["Suppression Pixels Chauds<br/>(Remplacement Médian)"]
    HotPix --> Calibrated["Trame Calibrée"]
```

---

### 1. Soustraction du Master Dark

* **Objectif** : Élimine le signal thermique résiduel et les défauts de fabrication répétables du capteur.
* **Exigence** : Un Master Dark capturé avec le même gain, temps d'exposition et température que la session d'acquisition.
* **Formule** :
  $$I_{\text{corrigée}}(x,y) = \max\left(0, I(x,y) - I_{\text{dark}}(x,y)\right)$$

---

### 2. Correction par Master Flat

* **Objectif** : Corrige le vignetage optique et fait disparaître les anneaux d'ombre caractéristiques des poussières (*dust donuts*).
* **Formule** :
  $$I_{\text{corrigée}}(x,y) = \frac{I(x,y)}{\max(\epsilon, I_{\text{flat}}(x,y))} \times \overline{I_{\text{flat}}}$$

---

### 3. Élimination des Pixels Chauds (*Hot Pixels*)

Les capteurs CMOS planétaires présentent fréquemment des pixels saturés blancs fixes.
* CassiniFlow identifie automatiquement les pixels isolés dont l'intensité dépasse l'environnement local de plus de 5 écarts-types.
* La valeur erronée est remplacée en temps réel par la médiane locale 3×3, sans dégrader les détails planétaires adjacents.

