# Setu Share & Print (Windows Desktop Agent)

**Version:** `1.1.0`  
**Platform:** Windows 10 / 11 (64-bit)  
**Download:** [Download SetuShare-Setup-v1.1.0.zip](https://github.com/maulidigitalcreation/Setu-Mitra-Desktop/raw/main/SetuShare-Setup-v1.1.0.zip)  
**Companion Apps:**
- **Android App:** `com.setumitra.mobile` ([Google Play Store](https://play.google.com/store/apps/details?id=com.setumitra.mobile))
- **Setu Mitra Web PWA:** [mahaforms.in/setu-mitra](https://mahaforms.in/setu-mitra)

---

## Key Features
- **Instant LAN File & Chat Sharing:** Send and receive PDFs, images, and text messages between Android and Windows PC with live sidebar contact notifications and drag-and-drop support.
- **In-App Image & PDF Preview:** View image thumbnails, PDF page previews, and full-screen in-app previews directly inside the app window.
- **High-Precision & Duplex Printing:** Supports exact-millimeter passport photo printing, 2-sided (Duplex) printer detection and printing, and a dedicated **Prints** history tab (auto-clears daily) with **Retry** and **Reprint (+1 Copy)**.
- **Zero-Browser-Bar Native Window:** Launches in a fixed-size native WebView2 window with the Setu Share icon and system tray support.
- **Auto-Update Check:** Automatically checks `setu-agent-version.json` and notifies users when a new version is available.

---

## Installation (Windows)
1. Download [SetuShare-Setup-v1.1.0.zip](https://github.com/maulidigitalcreation/Setu-Mitra-Desktop/raw/main/SetuShare-Setup-v1.1.0.zip).
2. Extract the ZIP and double-click `SetuShare-Setup.exe`.
3. Launch **Setu Share & Print** from the Desktop or Start Menu.
4. Scan the QR code (or enter the 6-digit PIN) from the Setu Mitra Android app.

---

## Hosting & Release Notes
- Upload `SetuShare-Setup-v1.1.0.zip` to **GitHub Releases** (recommended) or **Cloudflare R2**.
- Update `downloadUrl` in `setu-agent-version.json` with the public Release / R2 URL so both the website Download button and the Desktop App auto-updater stay in sync.
