<div align="right">
  <strong>Language:</strong> <b>English</b> | <a href="Home-FR">Français 🇫🇷</a>
</div>

<div align="center">

# Welcome to the CassiniFlow Wiki

![CassiniFlow Logo](images/cassiniflow_logo_full.png)

**High-Performance Astronomical Preprocessor for Planetary, Lunar, and Solar Lucky Imaging**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Platform: Windows & Linux](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-brightgreen.svg)]()
[![Runtime: .NET 10](https://img.shields.io/badge/Runtime-.NET%2010%20%2F%20C%23%2014-purple.svg)]()

</div>

---

### What is CassiniFlow?

**CassiniFlow** is a modern, high-speed, cross-platform preprocessor dedicated to astronomical *lucky imaging*. When imaging the planets (Jupiter, Saturn, Mars, Venus) or the Moon and Sun, atmospheric turbulence (*seeing*) constantly degrades frames, and telescope tracking errors cause targets to drift.

CassiniFlow processes raw video streams and astronomical file sequences to prepare them for stacking tools such as **AutoStakkert!**, **Registax**, or **Siril**:
- 🎯 **Planetary Centering & Stabilization**: Detects the planetary limb or disc, computes the precise Center of Gravity (CoG), and centers every frame automatically.
- 📐 **Dynamic Cropping**: Drastically reduces frame file sizes (e.g. from 4K/1080p full sensor to 512×512 or 800×800 around the planet).
- 🏆 **Atmospheric Seeing Grading**: Evaluates each frame with gradient sharpness and Laplacian variance, keeping only the sharpest top-K% frames.
- 🌈 **Fast & High-Quality Debayering**: Supports RGGB, BGGR, GBRG, and GRBG matrices with Bilinear, High-Quality Linear, and Malvar-He-Cutler algorithms.
- ⏱️ **WinJUPOS Integration**: Retains sub-millisecond frame UTC timestamps in SER format and exports WinJUPOS-compliant filenames for planetary de-rotation.
- ⚡ **Ultra-Low Memory Footprint**: Single-Pass Bounded Top-K Min-Heap architecture keeps RAM consumption under **900 MB** even when processing massive 50+ GB raw SER captures.

---

### Key Workflows

```mermaid
flowchart LR
    A["Raw Capture<br/>(SER, FITS, AVI, MP4)"] --> B["CassiniFlow Preprocessing<br/>(Centering, Debayer, Top-K Sorting, Crop)"]
    B --> C["Optimized SER / FITS"]
    C --> D["Stacking<br/>(AutoStakkert!, Siril)"]
    D --> E["De-rotation<br/>(WinJUPOS)"]
    E --> F["Sharpening & Post-processing<br/>(Registax Wavelets, PixInsight, AstroSurface)"]
```

---

### Quick Navigation

| Topic | Description |
| :--- | :--- |
| **[Installation & Requirements](Installation-and-Requirements)** | Supported OS (Windows, Linux, WSL2), dependencies, and runtime options. |
| **[Quickstart Guide](Getting-Started)** | Preprocess your first SER capture in 3 minutes. |
| **[Supported Formats](Supported-Formats)** | SER 8/16-bit, FITS mono/color, AVI, MP4, image sequences. |
| **[GUI Overview](GUI-Overview)** | Guide to the Avalonia desktop interface and real-time AstroViewer. |
| **[Centering & Cropping](Centering-and-Cropping)** | Limb detection, planet diameter estimation, dynamic crop. |
| **[Debayering Guide](Debayering-Guide)** | Bayer color demosaicing and algorithm comparison. |
| **[Atmospheric Quality Grading](Quality-Grading)** | Seeing ranking algorithms and bounded heap filtering. |
| **[Calibration](Calibration)** | Applying Master Dark, Master Flat, and Hot-Pixel correction. |
| **[WinJUPOS Integration](WinJUPOS-Integration)** | Timestamp preservation and standard planetary naming. |
| **[CLI Reference](CLI-Reference)** | Headless automation and batch processing flags. |
| **[Troubleshooting](Troubleshooting)** | Solutions for common issues on Windows and Linux. |
| **[Hexagonal Architecture](Hexagonal-Architecture)** | Developer guide: Domain-Driven Design, ports, adapters, and zero-allocation. |

