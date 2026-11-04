<div align="right">
  <strong>Language:</strong> <b>English</b> | <a href="Getting-Started-FR">Français 🇫🇷</a>
</div>

# Quickstart Guide

Process and stack your first planetary capture in less than 3 minutes.

---

### Step 1: Launch & Load Your Video

1. Launch `CassiniFlow.Desktop`.
2. Drag and drop your raw video capture file (e.g., `Jupiter_2026-10-15_2210.ser`) directly onto the **File Queue** area on the left panel, or click **Add Files**.
3. The first frame will immediately load into the **AstroViewer** central display.

---

### Step 2: Choose Workflow Mode

In the **Processing Options** panel, pick your preferred mode:
* **Direct Stream All-In-One** *(Recommended)*: Complete pipeline in one click—centers, debayers, tracks multi-zone alignment points, and stacks the final master image directly.
* **Pre-Processing Only**: Centers, crops, and grades frames, exporting an optimized SER/FITS sequence.
* **Stacking Only**: Performs multi-zone alignment and stacking on a previously stabilized sequence.

---

### Step 3: Configure Planetary Centering & Crop

1. Under **Centering & Crop**:
   - Check **Enable Centering**: CassiniFlow will locate the planetary disc or limb and calculate its Center of Gravity (CoG).
   - Check **Auto-detect Size** or set a fixed crop box (e.g., `512 × 512` or `640 × 640`).
2. Move the frame slider below the viewer to verify that the yellow reticle tracks the planet accurately across different frames.

> [!TIP]
> Cropping from 1920×1080 down to 512×512 reduces frame data by nearly **88%**, accelerating multi-zone cross-correlation and memory throughput by an order of magnitude.

---

### Step 4: Configure Debayering (Color Cameras)

If your camera has a color CMOS sensor (OSC) capturing in RAW format:
1. Enable **Debayer**.
2. Select your sensor matrix (e.g. `RGGB`, `BGGR`, `GBRG`, or `GRBG`).
3. Choose an interpolation algorithm:
   - **Bilinear**: Ultra fast.
   - **HQ Linear**: High quality balance.
   - **Malvar-He-Cutler**: Recommended for fine details (cloud bands, Cassini division).

---

### Step 5: Multi-Zone Stacking & Quality Parameters

1. In the **Stacking & Alignment** section:
   - Set your **Alignment Tile Size** (default: `48 px`).
   - Define stack tiers (e.g., `15%`, `25%`, `50%` of best frames).
   - Enable **Drizzle** (`1.5×` or `3.0×`) if you want sub-pixel upscaling.
   - Check **Atmospheric Dispersion Correction (ADC)** to align color channels automatically.

---

### Step 6: Execute & View Final Master

1. Click **Start Processing**.
2. Watch the live progress report showing detection, alignment point correlation, and summation.
3. Once completed, your stacked master images (`.fits`, `.tif`, or `.png`) are saved in the output directory, ready for planetary de-rotation under WinJUPOS or finishing with wavelets!
