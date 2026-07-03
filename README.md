# Vaelro Contact Card

A digital business card / contact QR code for Liam Bloedow (Vaelro Co-Founder), built as an installable web app.

## What it does

- Displays a QR code that scans directly into a phone's contacts (vCard format)
- "Save Contact" button as a fallback for downloading the `.vcf` file
- Installable as a home-screen app on iOS/Android (PWA) — opens full-screen, no browser chrome

## Hosting

Served via GitHub Pages from this repo's `main` branch, root folder.

## Installing on iPhone

1. Open the GitHub Pages URL in **Safari**
2. Tap the **Share** icon
3. Tap **Add to Home Screen**
4. It'll appear as a "Vaelro" app icon on your home screen

## Files

- `index.html` — the contact card page
- `qr.png` — pre-generated QR code (vCard payload)
- `manifest.json` — PWA manifest (name, icons, display mode)
- `sw.js` — service worker for offline caching / installability
- `icon-192.png`, `icon-512.png` — app icons
