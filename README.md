# 🕉️ S2 Sanskrit Semester Study & Exam Prep Hub (PWA & Web App)

An interactive, offline-capable Progressive Web App (PWA) and study hub for the **S2 Sanskrit Semester Curriculum**. Features interactive declension matrices, 5-Lakāra verb conjugation tools, Svara Sandhi equation solvers, Upasarga derivations, Visheṣaṇa-Visheṣya rules, 1-100 numbers, and full exam prep quiz modules.

---

## 📁 Repository Structure

```
.
├── index.html               # Main interactive study hub (all 9 modules & drills)
├── manifest.json            # PWA Web App manifest for desktop & mobile installation
├── sw.js                    # Service Worker script for 100% offline access
├── icon-192.png             # Mobile app icon (192x192)
├── icon-512.png             # High-res app icon (512x512)
├── README.md                # Deployment and installation guide
└── sources/                 # Source curriculum catalog & media files
    ├── sources_catalog.md   # Complete catalog of all 50 notebook source documents
    └── WhatsApp_Image_*     # Image reference notes
```

---

## 🚀 How to Host on GitHub Pages

1. Create a new public repository on [GitHub](https://github.com) named `sanskrit-study-hub`.
2. Upload all files from this folder into the repository root (`main` branch).
3. Go to **Settings → Pages**:
   - Under **Build and deployment → Branch**, select **`main`** (or `master`) and folder **`/ (root)`**.
   - Click **Save**.
4. GitHub Pages will generate your live link at `https://<your-username>.github.io/sanskrit-study-hub/`.

---

## 📱 How to Install as an App (Works 100% Offline)

- **iPhone / iPad (iOS)**: Open your GitHub Pages link in **Safari**, tap the **Share** button, and select **"Add to Home Screen"**.
- **Android**: Open in **Google Chrome**, tap the 3-dots menu, and select **"Install App"** (or **"Add to Home Screen"**).
- **Windows / Mac**: Open in **Chrome** or **Edge**, click the **Install icon** in the address bar.

Once installed, the app launches in standalone mode without browser bars and works completely offline!
