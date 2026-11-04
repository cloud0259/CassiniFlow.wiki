<div align="right">
  <strong>Language:</strong> <b>English</b> | <a href="Installation-and-Requirements-FR">Français 🇫🇷</a>
</div>

# Installation & System Requirements

CassiniFlow is available as a portable self-contained application or framework-dependent package for **Windows (x64)** and **Linux (x64)**.

---

### System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 10/11 (64-bit)<br>Linux (Ubuntu 22.04+, Debian 12+, Fedora 38+) | Windows 11 (64-bit)<br>Ubuntu 24.04 LTS / WSL2 WSLg |
| **Processor (CPU)** | 4-core 64-bit x86-64 | 8+ core modern CPU (AMD Ryzen / Intel Core) with AVX2 support |
| **Memory (RAM)** | 4 GB | 8 GB+ (CassiniFlow consumes < 900 MB thanks to streaming) |
| **Storage** | Standard SATA SSD | Fast NVMe PCIe SSD (1 GB/s+ write speed recommended for 16-bit uncompressed SER) |
| **Graphics (GPU)** | OpenGL 3.3 compatible | Vulkan or DirectX 11+ compatible GPU for smooth UI rendering |

---

### Windows Installation

1. Navigate to the **[Latest Release](https://github.com/cloud0259/CassiniFlow/releases/latest)** on GitHub.
2. Download the Windows archive (e.g. `CassiniFlow-win-x64.zip` or the installer if provided).
3. Extract the `.zip` archive to a folder of your choice (e.g., `C:\Program Files\CassiniFlow` or `D:\Astro\CassiniFlow`).
4. Run `CassiniFlow.Desktop.exe` to launch the GUI, or use `CassiniFlow.Cli.exe` from PowerShell or Command Prompt.

> [!NOTE]
> Self-contained releases do **not** require installing .NET 10 manually; the required runtime libraries are bundled within the application.

---

### Linux Installation (Ubuntu, Debian, Fedora, Arch)

#### 1. Download & Extract
Download `CassiniFlow-linux-x64.tar.gz` from the [Releases page](https://github.com/cloud0259/CassiniFlow/releases/latest):

```bash
mkdir -p ~/cassiniflow
tar -xzf CassiniFlow-linux-x64.tar.gz -C ~/cassiniflow
cd ~/cassiniflow
chmod +x CassiniFlow.Desktop CassiniFlow.Cli
```

#### 2. Linux Dependencies
CassiniFlow relies on Avalonia UI and OpenCV native runtimes. Ensure the required system packages are installed:

* **Ubuntu / Debian / WSLg**:
  ```bash
  sudo apt-get update
  sudo apt-get install -y libx11-6 libx11-xcb1 libice6 libsm6 libfontconfig1 libgl1-mesa-glx
  ```

* **Fedora**:
  ```bash
  sudo dnf install -y libX11 libX11-xcb libICE libSM fontconfig mesa-libGL
  ```

#### 3. Run
* **Launch Desktop UI**:
  ```bash
  ./CassiniFlow.Desktop
  ```
* **Launch CLI Engine**:
  ```bash
  ./CassiniFlow.Cli --help
  ```

---

### Optional: FFmpeg Integration

CassiniFlow includes built-in high-performance decoders for SER, FITS, and standard OpenCV video containers. For specialized video formats (legacy MOV, specific codecs), CassiniFlow can invoke FFmpeg CLI automatically if `ffmpeg` is available on your system `PATH`.

