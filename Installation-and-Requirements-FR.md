<div align="right">
  <strong>Langue :</strong> <a href="Installation-and-Requirements">English 🇬🇧</a> | <b>Français 🇫🇷</b>
</div>

# Installation & Prérequis Système

CassiniFlow est distribué sous forme d'application autonome portable ou de package pour **Windows (x64)** et **Linux (x64)**.

---

### Configuration Requise

| Composant | Configuration Minimale | Configuration Recommandée |
| :--- | :--- | :--- |
| **Système d'exploitation** | Windows 10/11 (64-bit)<br>Linux (Ubuntu 22.04+, Debian 12+, Fedora 38+) | Windows 11 (64-bit)<br>Ubuntu 24.04 LTS / WSL2 avec WSLg |
| **Processeur (CPU)** | 4 cœurs x86-64 | 8 cœurs ou plus (AMD Ryzen / Intel Core) avec support AVX2 |
| **Mémoire Vive (RAM)** | 4 Go | 8 Go ou plus (CassiniFlow consomme < 900 Mo grâce au streaming de frames) |
| **Stockage** | Disque SSD SATA | SSD NVMe PCIe (débits d'écriture > 1 Go/s recommandés pour le SER 16-bit) |
| **Carte Graphique (GPU)** | Compatible OpenGL 3.3 | GPU compatible Vulkan ou DirectX 11+ pour un affichage UI fluide |

---

### Installation sous Windows

1. Rendez-vous sur la page des **[Dernières Versions (Releases)](https://github.com/cloud0259/CassiniFlow/releases/latest)** sur GitHub.
2. Téléchargez l'archive pour Windows (ex : `CassiniFlow-win-x64.zip`).
3. Décompressez l'archive dans le répertoire de votre choix (ex : `C:\Astro\CassiniFlow` ou `C:\Program Files\CassiniFlow`).
4. Lancez `CassiniFlow.Desktop.exe` pour l'interface graphique, ou utilisez `CassiniFlow.Cli.exe` depuis PowerShell / Invite de commandes.

> [!NOTE]
> Les versions autonomes (*self-contained*) n'exigent pas l'installation préalable du runtime .NET 10 ; tous les composants nécessaires sont directement intégrés.

---

### Installation sous Linux (Ubuntu, Debian, Fedora, Arch)

#### 1. Téléchargement et extraction
Téléchargez `CassiniFlow-linux-x64.tar.gz` depuis la [page des Releases](https://github.com/cloud0259/CassiniFlow/releases/latest) :

```bash
mkdir -p ~/cassiniflow
tar -xzf CassiniFlow-linux-x64.tar.gz -C ~/cassiniflow
cd ~/cassiniflow
chmod +x CassiniFlow.Desktop CassiniFlow.Cli
```

#### 2. Dépendances système
CassiniFlow s'appuie sur le moteur graphique Avalonia et le runtime natif OpenCV. Assurez-vous que les paquets système requis sont installés :

* **Ubuntu / Debian / WSL2 (WSLg)** :
  ```bash
  sudo apt-get update
  sudo apt-get install -y libx11-6 libx11-xcb1 libice6 libsm6 libfontconfig1 libgl1-mesa-glx
  ```

* **Fedora** :
  ```bash
  sudo dnf install -y libX11 libX11-xcb libICE libSM fontconfig mesa-libGL
  ```

#### 3. Exécution
* **Lancer l'interface graphique** :
  ```bash
  ./CassiniFlow.Desktop
  ```
* **Lancer le moteur CLI** :
  ```bash
  ./CassiniFlow.Cli --help
  ```

---

### Optionnel : Intégration de FFmpeg

CassiniFlow intègre ses propres décodeurs haute performance pour les formats SER, FITS et les conteneurs vidéo standard OpenCV. Pour des formats vidéos exotiques ou propriétaires, CassiniFlow peut invoquer le binaire FFmpeg s'il est présent dans votre variable d'environnement système `PATH`.

