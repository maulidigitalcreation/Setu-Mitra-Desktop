# Setu Share & Print (Windows Desktop Agent)

**Version:** `1.3.23`  
**Platform:** Windows 10 / 11 (64-bit)  
**Download:** [Download SetuShare-Setup-v1.3.23.zip](https://github.com/maulidigitalcreation/Setu-Mitra-Desktop/raw/main/SetuShare-Setup-v1.3.23.zip)  
**Companion Apps:**
- **Android App:** `com.setumitra.mobile` ([Google Play Store](https://play.google.com/store/apps/details?id=com.setumitra.mobile))
- **Setu Mitra Web PWA:** [mahaforms.in/setu-mitra](https://mahaforms.in/setu-mitra)

---

## Key Features (v1.3.23)
- **Duplicate Print Protection (New in v1.2.2):** Prevents automatic fallback/retry from printing a duplicate copy once a job has already been spooled to the printer (`alreadySpooled` safeguard).
- **Universal Windows Printing Engine:** Dual print pipeline using bundled `SumatraPDF.exe` + **Windows Native Print Spooler** (`Windows.Data.Pdf` + `System.Drawing.Printing`) fallback so physical printers (Canon, Kyocera, HP, Epson, etc.) print reliably without false offline blocks. Failed prints are auto-saved to Received Files **only** for external devices (mobile/LAN), never for local PC prints.
- **Default Windows PDF Viewer (`Setu PDF Viewer`):** Register via **Settings → Features & Quick Controls → Set as Default PDF App**. Includes page thumbnails, zoom, rotate, **Verify Digital Signature** (offline CCA India CA verification), right-click **Copy as Image / Save as Image**, 1-click **Print**, and **Open in SetuMitra**.
- **Generic Unicode & Multi-Language Support:** Full UTF-8 filename decoding (Marathi, Hindi, and all Unicode languages) plus bundled `cmaps` and `standard_fonts` for accurate offline PDF rendering in any language.
- **WhatsApp-Style Chat & Clean Actions:** Large inline image previews in chat with **Copy | Open in Folder | Delete** actions and a clean in-app preview modal.
- **Setu QuickLook (`Spacebar` Preview — Toggleable, Default ON):** Press `Spacebar` on any file or folder in File Explorer or Desktop to preview PDFs, Images, `.psd`, `.ai`, Text/Code, Video/Audio, Folders, and `.zip` archives.
- **GUI Setup Wizard & Clean Uninstaller:** Terms & Conditions, Firewall explanation (Port `41999`), Live Progress Bar, Desktop/Start Menu shortcuts, automatic old-version cleanup on upgrade, and native `Uninstall.exe`.
- **Sequential Print Queue & Pinned Forms ★:** 1-by-1 sequential printing with Pause/Stop/Retry/Reprint, permanently saved **Pinned Forms ★**, and fast Windows Printer discovery.
- **Auto-Update Check:** Checks `setu-agent-version.json` and notifies users when a new version is available.

---

## Installation (Windows)
1. Download [SetuShare-Setup-v1.3.23.zip](https://github.com/maulidigitalcreation/Setu-Mitra-Desktop/raw/main/SetuShare-Setup-v1.3.23.zip).
2. Extract the ZIP and double-click `SetuShare-Setup.exe`.
3. Accept the Terms & Conditions, review Firewall permission, and click **Install**.
4. Scan the QR code (or enter the 6-digit PIN) from the Setu Mitra Android app.



































