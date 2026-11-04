<div align="right">
  <strong>Language:</strong> <b>English</b> | <a href="GUI-Overview-FR">Français 🇫🇷</a>
</div>

# Graphical User Interface (Desktop GUI)

CassiniFlow features a reactive desktop interface powered by **Avalonia UI 11.2** and **CommunityToolkit.Mvvm**, offering native themes (Dark, Light, Night/Red) and dynamic English/French localization.

![CassiniFlow Interface](images/cassiniflow_screen_dark.png)

---

### Layout Structure

The interface is divided into four main sections:

```text
┌─────────────────┬──────────────────────────────────┬────────────────────────┐
│  1. File Queue  │       2. AstroViewer Area        │  3. Processing Panel   │
│                 │                                  │                        │
│ - Input Files   │ - Pan & Zoom Canvas              │ - Centering & Crop     │
│ - Batch / Join  │ - Centering Reticle Overlays     │ - Debayer & Color      │
│ - File Info     │ - Quality Curve Display          │ - Quality Grading      │
│                 │ - Frame Navigation Slider        │ - Calibration & Output │
├─────────────────┴──────────────────────────────────┴────────────────────────┤
│                       4. Progress & Telemetry Bar                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 1. File Queue (Left Panel)

* **Drag-and-Drop**: Drop files or folders directly into the queue.
* **Mode Selection**:
  * **Batch Mode**: Each file is processed independently into its own output file.
  * **Join Mode**: Multiple sequential capture files (e.g. split recordings) are merged chronologically into a single continuous SER file.
* **Metadata Inspector**: Shows file dimensions, total frame count, frame rate (FPS), and recorded timestamps.

---

### 2. AstroViewer Central Display

The `AstroViewerControl` is a custom GPU-accelerated viewer designed specifically for planetary analysis:
* **Interactive Navigation**:
  * **Zoom**: Mouse wheel or pinch gesture.
  * **Pan**: Click and drag with mouse or trackpad.
  * **1:1 Pixel Mapping**: Quick toggle button to inspect at 100% native resolution.
* **Overlays & Reticles**:
  * **Yellow Crosshair**: Represents the calculated Center of Gravity (CoG).
  * **Bounding Box**: Shows the proposed crop region in real time.
* **Navigation Scrubber**: Scrub back and forth across frames instantly with zero lag.

---

### 3. Processing Options (Right Panel)

Grouped into intuitive collapsible accordions:
1. **Centering & Detection**: Minimum planet size, overexposure threshold, automatic diameter estimator.
2. **Cropping**: Centered fixed or dynamic crop dimensions ($W \times H$), coordinate offsets.
3. **Debayering**: Matrix choice (RGGB, BGGR, GBRG, GRBG) and algorithm (Bilinear, HQ, Malvar-He-Cutler).
4. **Quality & Seeing Selection**: Percentage or top count threshold, metric selection.
5. **Calibration**: Master Dark, Master Flat, and Hot-Pixel elimination.
6. **Output**: Target format (SER, FITS, AVI, etc.), WinJUPOS naming toggle, output directory.

---

### 4. Bottom Status & Telemetry Bar

During execution, the status bar delivers live performance statistics:
* Processing speed in **Frames Per Second (FPS)**.
* Percentage completion and estimated time remaining (ETA).
* Working RAM consumption and active CPU thread utilization.

