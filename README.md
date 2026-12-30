# VIN Character Checker

**Live app:** https://rashidia.github.io/VIN-Character-Checker/

A single-file, browser-only tool that confirms the **VIN on the AIS (Assembly Operation Sheet) QR code** matches the **VIN printed on the vehicle's VIN sticker**. Scan the QR, show the sticker, and the app reads both and tells you **MATCH** or **NOT MATCH** — no typing, no photo upload, no server.

Built for production-line quality checks (pokayoke: VIN confirmation before the vehicle moves on).

---

## How to use

Open the live link on a phone (or a laptop with a webcam) and allow camera access.

1. **Scan the QR on the AIS** – the camera starts automatically. Fit the QR inside the **blue square**. The VIN is extracted from the QR text.
2. **Read the VIN sticker** – **Live read** starts automatically after the QR is read. Fit the VIN line(s) inside the **blue box** and hold steady. The app reads the text (and the sticker barcode, if your browser supports it) and stops when it is sure.
3. **Check the result** – a big **✔ MATCH** (green) or **✖ NOT MATCH** (red) appears. Both VINs are shown character by character and any differing character is highlighted in red.
4. Press **Next vehicle ↺** to clear the screen and scan the next one.

### Manual / backup options
| Situation | What to do |
|---|---|
| Live read struggles (glare, curved sticker) | Press **📷 Capture sticker**, drag a box around the VIN lines, then **🔎 Read VIN (OCR)** |
| Photo already taken | **Upload photo** (sticker) or **Upload QR photo** |
| OCR mis-reads a character | Correct it in the text field — the result updates immediately |
| Different VIN prefix | Change the **VIN must start with** field (default `PL1`) |
| Several cameras (USB webcam, rear/front) | Choose from the camera drop-down, **Refresh** if you plug one in |

---

## Features

- QR scan restricted to the blue box → fast detection (uses the browser's built-in scanner where available, jsQR as fallback)
- Auto-start: QR scan on page open, VIN live read right after the QR
- OCR (Tesseract.js) tuned for white-on-black stickers: auto-invert, contrast stretch, padding, block-of-text reading
- Sticker barcode read first when supported (instant, more reliable than OCR)
- VIN rules applied: 17 characters, never contains **I, O, Q** (OCR confusions `O→0`, `Q→0`, `I→1` are corrected automatically), must start with the chosen prefix
- Character-by-character comparison with mismatches highlighted
- Handles QR codes that contain extra text around the VIN
- Result log with timestamp, optional operator / body number, and **CSV export**
- Camera selection: rear / front / any USB webcam
- Runs 100 % in the browser — **images are not uploaded anywhere**

---

## Tips for reliable reading

- Fill the blue box with the QR / VIN lines; too small in the box is the most common cause of slow or failed reads.
- Hold the phone about 15–25 cm from the sticker.
- Tilt slightly to remove reflections on the glossy sticker; use good, even light.
- Treat every red character as a **stop**: check the sticker by eye before accepting. OCR can confuse similar characters (e.g. 8/B, 5/S, 0/D).

---

## Requirements

- A modern browser (Chrome / Edge on Android and desktop recommended; Safari on iOS works with the OCR path)
- **HTTPS** (the GitHub Pages link is fine) or `localhost` — browsers block the camera on plain `http://`
- Internet connection on first load (QR and OCR libraries are loaded from a CDN; the OCR language data is downloaded once)
- Camera permission granted

---

## Deploy on GitHub Pages

1. Create the repository `VIN-Character-Checker`.
2. Upload the app file as **`index.html`** (the file delivered as `VIN_Match_Checker.html`, renamed).
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
4. The app is then served at https://rashidia.github.io/VIN-Character-Checker/

## Tech

Plain HTML / CSS / JavaScript, single file. Libraries via CDN: [jsQR](https://github.com/cozmo/jsQR) (QR fallback) and [Tesseract.js](https://github.com/naptha/tesseract.js) (OCR). Browser APIs: `getUserMedia`, `BarcodeDetector` (optional).

## Limitations

- OCR is not 100 % accurate; the app is a **verification aid** — always review highlighted differences.
- Reading depends on camera quality, lighting and sticker condition.
- `BarcodeDetector` is not available in every browser; the app falls back to OCR automatically.
- Not tested against every VIN sticker layout: if your sticker format differs, adjust the **VIN prefix** or use the capture + drag-box mode.

## Privacy

All processing happens locally on the device. No images, VINs or logs are sent to any server; the log is stored only in the browser's local storage on that device.
