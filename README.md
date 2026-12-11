# Storage-managment
#📦 Storage Room Food Inventory

A fast, mobile-first Progressive Web App (PWA) built as a single index.html file to track food products in your pantry or storage room. Scan grocery barcodes (UPC/EAN) or QR codes, stack duplicate items automatically, track expiration dates, and sync across devices—online or offline.

#✨ Features

Dual Barcode & QR Code Scanner: Uses your phone or laptop camera (html5-qrcode) to scan standard grocery barcodes and QR codes, automatically fetching product names from Open Food Facts.

Custom Code Memory: Unknown barcodes can be named once and are remembered automatically for future scans.

Smart Item Stacking (x2, x3, ...): Scanning or typing a food item already on your list increments its counter instead of creating duplicates, with quick + and - controls.

Expiration Date Tracking: Add optional expiration dates with color-coded alerts for items expiring within 7 days or already expired.

Offline-First + 24/7 Cloud Sync: Saves everything locally in localStorage so it works with zero internet, and automatically queues and syncs changes to Firebase Firestore when back online.

Lockable Room Name & Direct Sharing: Lock a custom room name on each device so it never resets, sync live across family devices, or send/import formatted lists via WhatsApp, Viber, or SMS.

Bilingual & Responsive: Instant English / Greek (EN / EL) toggle, Light/Dark mode, and installable on Android, iOS, Windows, and macOS.

#🚀 Quick Start

Host Online (HTTPS required for camera access):

Enable GitHub Pages in this repository (Settings → Pages → main branch), or drag index.html onto Netlify Drop.

Install on Your Device:

Open your hosted link in Brave, Chrome, Edge, or Safari and select Add to Home Screen / Install App.

Optional 24/7 Cloud Sync (Zero Hardcoded Keys):

Tap the Room button (My Pantry 🔒) in the top-right corner → Configure under 24/7 Cloud Sync (Firebase) → paste your own firebaseConfig object. It is saved privately in your browser's localStorage.
