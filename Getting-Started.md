<div align="right">
  <strong>Language:</strong> <b>English</b> | <a href="Getting-Started-FR">Français 🇫🇷</a>
</div>

# Quickstart Guide

Preprocess your first planetary capture in less than 3 minutes.

---

### Step 1: Launch & Load Your Video

1. Launch `CassiniFlow.Desktop`.
2. Drag and drop your raw video capture file (e.g., `Jupiter_2026-10-15_2210.ser`) directly onto the **File Queue** area on the left panel, or click **Add Files**.
3. The first frame will immediately load into the **AstroViewer** central display.

---

### Step 2: Configure Planetary Centering & Crop

1. In the **Processing Options** panel on the right:
   - Check **Enable Centering**: CassiniFlow will locate the planetary disc or limb and calculate its Center of Gravity (CoG).
   - Check **Auto-detect Size** or set a fixed crop box (e.g., `512 × 512` or `640 × 640`).
2. Move the frame slider below the viewer to verify that the yellow reticle tracks the planet accurately across different frames.

> [!TIP]
> Cropping from 1920×1080 down to 512×512 reduces the final file size by nearly **88%**, accelerating subsequent AutoStakkert! alignment points and stacking by a factor of 5 to 10.

---

### Step 3: Configure Debayering (Color Cameras)

If your camera has a color CMOS sensor (OSC - One Shot Color) capturing in RAW format:
1. Enable **Debayer**.
2. Select your sensor matrix (e.g. `RGGB`, `BGGR`, `GBRG`, or `GRBG`).
3. Choose an interpolation algorithm:
   - **Bilinear**: Ultra fast.
   - **HQ Linear**: High quality balance.
   - **Malvar-He-Cutler**: Recommended for fine details (cloud bands, Cassini division).

---

### Step 4: Quality Ranking (Atmospheric Seeing)

1. Enable **Quality Sorting**.
2. Choose your filter strategy:
   - **Percentage**: e.g., Keep **25%** or **30%** of the sharpest frames.
   - **Fixed Count**: e.g., Keep top **1,500 frames**.
3. Algorithm: Choose `Gradient Sharpness` (best for planetary and lunar details).

---

### Step 5: Execute & Export

1. Select your target **Output Format** (default: `SER (High Performance)`).
2. Choose your output folder.
3. Click **Start Processing**.
4. Observe the progress bar and real-time throughput metrics (FPS, elapsed time, memory usage).

Once finished, open your output SER file directly in **AutoStakkert!** or **Siril** for stacking!

