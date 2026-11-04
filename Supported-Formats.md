<div align="right">
  <strong>Language:</strong> <b>English</b> | <a href="Supported-Formats-FR">Français 🇫🇷</a>
</div>

# Supported Formats & Codecs

CassiniFlow includes custom native decoders and encoders for astronomical files, supplemented by high-speed OpenCV and FFmpeg pipelines.

---

### Inbound (Read) Formats

| Format | Extension | Bit Depth | Color Mode | Metadata & Details |
| :--- | :--- | :--- | :--- | :--- |
| **SER (Lucam Recorder)** | `.ser` | 8-bit, 16-bit | Mono, Bayer RAW, RGB | High-performance streaming reader. Full header parsing and per-frame UTC trailer timestamp extraction. |
| **FITS** | `.fits`, `.fit` | 8-bit, 16-bit, 32-bit | Mono, 3D Color Cube | Standard astronomical format with header card parsing (DATE-OBS, EXPTIME, TELESCOP, INSTRUME). |
| **AVI (Astronomical & Universal)** | `.avi` | 8-bit | Mono, RAW8, RGB24, YUV | Decoded via OpenCV native backend. Supports legacy astronomical uncompressed and DIB AVI containers. |
| **MP4 / MOV / MKV** | `.mp4`, `.mov`, `.mkv` | 8-bit | Color (YUV420p) | Decoded via OpenCV and fallback FFmpeg CLI backend. Useful for smartphone astro-video captures. |
| **Still Image Sequences** | `.bmp`, `.png`, `.tif` | 8-bit, 16-bit | Mono, RGB | Single images or directory image sequences. |

---

### Outbound (Export) Formats

| Format | Extension | Best Used For | Notes |
| :--- | :--- | :--- | :--- |
| **SER** *(Recommended)* | `.ser` | Native CassiniFlow Stacking & Preprocessing | **Lossless**. Preserves sub-millisecond timestamps per frame. Ideal for lucky imaging pipelines. |
| **FITS** | `.fits` | Professional stacking, photometry | Astronomical standard 16-bit integer cube or sequence. |
| **AVI** | `.avi` | Compatibility with older tools | Uncompressed DIB format. Max 2 GB/4 GB file size limit apply per standard AVI spec. |
| **MP4** | `.mp4` | Web sharing, documentation | H.264 compressed video. |
| **BMP / PNG / TIFF** | `.png`, `.tif` | Single frame exports, inspection | Full 16-bit support for TIFF. |

---

### The SER Format & Timestamps

The SER format is the gold standard for high-framerate planetary imaging because it avoids video compression artifacts and stores an exact UTC timestamp array in its trailer.

CassiniFlow:
1. Reads each frame's original timestamp.
2. Dynamically re-indexes timestamps when frames are rejected or quality-sorted.
3. Computes the exact midpoint observation time required for **WinJUPOS** planetary de-rotation calculations.

