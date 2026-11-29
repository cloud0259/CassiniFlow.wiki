<div align="right">
  <strong>Language:</strong> <b>English</b> | <a href="Timestamp-and-Export-Naming-FR">Français 🇫🇷</a>
</div>

# Timestamp Preservation & Standard Astronomical Naming

Rapid planetary rotation limits single-sequence exposure times: Jupiter completes a full rotation in just 9 hours and 55 minutes, causing visible surface smearing in video captures exceeding 2 to 3 minutes.

CassiniFlow preserves sub-millisecond UTC timing metadata throughout both **offline preprocessing** and **Live Stacking Studio** capture, ensuring accurate ephemeris alignment and longitude tracking.

---

### Standard Astronomical Timestamped Filename Format

CassiniFlow supports standard mid-observation UTC timestamped naming:

```text
YYYY-MM-DD-HHMM_S-Target[_Filter]
```

* **Example**:
  `2026-10-15-2142_3-Jupiter-RGB.ser`
  *(Recorded on October 15, 2026 at 21h 42m 18s UTC, corresponding to 42.3 minutes)*.

When **Astronomical Timestamped Naming** is enabled in CassiniFlow:
1. Original SER frame UTC timestamps (or live capture start/end times) are scanned.
2. The exact mathematical **median observation instant** of the retained frames is computed.
3. The exported SER, FITS, or TIFF file is automatically named with the decimal minute fraction.

---

### SER v3 Trailer & `.CameraSettings.txt` Sidecar Preservation

Unlike generic video trimmers that discard timing metadata:
* CassiniFlow writes a compliant **SER v3** timestamp trailer (`DateTime` / `DateTimeUtc` ticks) for every frame kept in the output sequence, as well as the exact mid-point timestamp for stacked master images.
* In **Live Stacking Studio**, every recorded `.ser` sequence also generates a `.CameraSettings.txt` sidecar containing `[Instrument]`, `Colour Space`, `Bayer`, `Exposure`, `Gain`, `Offset`, and UTC `Start` / `End` timestamps for seamless downstream re-ingestion.
* Even in the event of an unexpected interruption, `EmergencySave()` safely finalizes both the `.ser` header/trailer and the `.CameraSettings.txt` sidecar.
