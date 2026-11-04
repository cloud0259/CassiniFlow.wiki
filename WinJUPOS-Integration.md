<div align="right">
  <strong>Language:</strong> <b>English</b> | <a href="WinJUPOS-Integration-FR">Français 🇫🇷</a>
</div>

# WinJUPOS Integration & Planetary De-rotation

Rapid planetary rotation limits exposure times: Jupiter completes a full rotation in just 9 hours and 55 minutes, causing visible surface smearing in video captures exceeding 2 to 3 minutes.

To overcome this, planetary astrophotographers use **WinJUPOS** de-rotation. CassiniFlow bridges raw captures directly into the WinJUPOS ecosystem.

---

### Normalized WinJUPOS Filename Standard

WinJUPOS requires precise mid-observation UTC timestamps embedded in the filename:

```text
YYYY-MM-DD-HHMM_S-System[_Target]
```

* **Example**:
  `2026-10-15-2142_3-Jupiter-RGB.ser`
  *(Recorded on October 15, 2026 at 21h 42m 18s UTC, corresponding to 42.3 minutes)*.

When **Enable WinJUPOS Naming** is checked in CassiniFlow:
1. The original SER frame timestamps are scanned.
2. The exact mathematical **median observation instant** of the filtered output frames is calculated.
3. The exported SER or FITS file is automatically named with the correct decimal timestamp format.

---

### Frame Re-indexing & Timestamp Preservation

Unlike standard video trimmers that destroy timing metadata:
* CassiniFlow writes a fresh, compliant Lucam SER timestamp array in the output file header, while also calculating the exact mid-point timestamp for stacked master images.
* Measurement tools like WinJUPOS read these timestamps natively, guaranteeing high-accuracy ephemeris alignment and longitude measurement.

