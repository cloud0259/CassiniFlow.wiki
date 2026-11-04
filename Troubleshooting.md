<div align="right">
  <strong>Language:</strong> <b>English</b> | <a href="Troubleshooting-FR">Français 🇫🇷</a>
</div>

# Troubleshooting & Frequently Asked Questions (FAQ)

### Frequently Asked Questions (FAQ)

#### 1. Why does my planet have strange green or magenta colors after debayering?
* **Cause**: The Bayer color matrix pattern does not match your camera's physical sensor layout.
* **Fix**: In the **Debayering** section, switch between `RGGB`, `BGGR`, `GBRG`, and `GRBG`. Most modern Sony IMX sensors use `RGGB`.

#### 2. Why does CassiniFlow report "Object Not Found" or reject all frames?
* **Cause**: The detection threshold may be higher than the target's brightness, or clouds passed over the field.
* **Fix**:
  - Lower the **Manual Detection Threshold** (e.g. from 40 down to 15-20 for faint targets like Uranus or Neptune).
  - Uncheck **Reject Under Minimum Size** or decrease the pixel size threshold.

#### 3. How can I ensure the file size remains as small as possible?
* **Fix**: Enable **Cropping**. Cropping a 1920×1080 sensor frame down to a 512×512 bounding box reduces the data volume by almost 90%, speeding up both disk writing and subsequent AutoStakkert! stacking.

---

### Common Issues on Linux

#### Error: `libOpenCvSharpExtern.so: cannot open shared object file`
* **Cause**: Missing system multimedia dependencies.
* **Fix**: Install required X11, GL, and font libraries on Ubuntu/Debian:
  ```bash
  sudo apt-get update
  sudo apt-get install -y libx11-6 libx11-xcb1 libice6 libsm6 libfontconfig1 libgl1-mesa-glx
  ```

#### Display Issues under WSL2 (Windows Subsystem for Linux)
* Ensure you are running Windows 11 with **WSLg** enabled for native GUI rendering, or run the native Windows build `CassiniFlow.Desktop.exe`.

---

### Performance & Hardware Tips

* **Disk I/O**: High-speed SER 16-bit streams write data at several hundred megabytes per second. Run CassiniFlow on an NVMe SSD rather than a mechanical spinning hard drive (HDD) or USB flash thumb drive.
* **Multi-Threading**: CassiniFlow automatically scales across all available CPU cores. To leave resources available for capture software running concurrently, set the CPU throttling slider (e.g., `-cpu=70`).

