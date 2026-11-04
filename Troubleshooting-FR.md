<div align="right">
  <strong>Langue :</strong> <a href="Troubleshooting">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Dépannage & Foire Aux Questions (FAQ)

### Foire Aux Questions (FAQ)

#### 1. Pourquoi ma planète apparaît-elle verte ou violette après débayérisation ?
* **Cause** : La matrice de filtres sélectionnée ne correspond pas à l'agencement physique du capteur.
* **Solution** : Dans le panneau **Débayérisation**, essayez les différentes options : `RGGB`, `BGGR`, `GBRG` ou `GRBG`. La majorité des capteurs récents Sony IMX utilisent la disposition `RGGB`.

#### 2. Pourquoi CassiniFlow indique "Objet non trouvé" ou rejette toutes mes images ?
* **Cause** : Le seuil de détection est supérieur à la luminosité de la planète, ou des nuages denses ont occulté la cible.
* **Solution** :
  - Diminuez le **Seuil manuel de détection** (passez-le par exemple de 40 à 15-20 pour les cibles peu lumineuses comme Uranus ou Neptune).
  - Réduisez la valeur de **Taille minimale de l'objet en pixels**.

#### 3. Comment réduire au maximum la taille de mes fichiers et accélérer le traitement ?
* **Solution** : Activez le **Recadrage (Crop)**. Passer d'une image native de 1920×1080 à un cadre centré de 512×512 réduit le poids du fichier de près de 90%, ce qui accélère l'écriture disque et divise le temps de calcul sous AutoStakkert! par 5 à 10.

---

### Problèmes Spécifiques sous Linux

#### Erreur : `libOpenCvSharpExtern.so: cannot open shared object file`
* **Cause** : Il manque des bibliothèques dynamiques X11 / OpenGL sur votre système.
* **Solution** : Installez les paquets requis sous Ubuntu / Debian :
  ```bash
  sudo apt-get update
  sudo apt-get install -y libx11-6 libx11-xcb1 libice6 libsm6 libfontconfig1 libgl1-mesa-glx
  ```

#### Affichage sous WSL2 (Windows Subsystem for Linux)
* Assurez-vous d'avoir activé **WSLg** (disponible sous Windows 11) pour l'affichage graphique natif Wayland/X11, ou utilisez directement l'exécutable natif Windows `CassiniFlow.Desktop.exe`.

---

### Optimisation Matérielle & Performances

* **Débit Disque** : Le traitement en 16-bit non compressé génère des débits d'écriture de plusieurs centaines de mégaoctets par seconde. Il est vivement conseillé d'utiliser un SSD NVMe plutôt qu'un disque dur mécanique ou une clé USB 2.0.
* **Charge Processeur** : CassiniFlow parallélise le traitement sur tous les cœurs CPU disponibles. Pour éviter de saturer une machine pendant une séance d'acquisition en direct, réglez la limite d'utilisation processeur (ex : `-cpu=70`).

