# 🗺️ GIS Capture The Flag (CTF) Tracker

Project ini adalah implementasi Sistem Informasi Geografis (GIS) berbasis Web untuk pelacakan titik lokasi (Flag) dalam permainan Capture The Flag. Dibangun menggunakan arsitektur **Vanilla JS ES6 Modules** modern dan library **JSCroot**.

## 🚀 Teknologi yang Digunakan

- **Frontend Logic:** Vanilla JavaScript (ES6 Modules)
- **Core Library:** [JSCroot](https://jscroot.github.io/) (Croot.js)
- **Map Engine:** [Leaflet.js](https://leafletjs.com/)
- **Backend Data:** JSON over HTTP (Github Raw Content/Lemes)
- **Styling:** CSS3 Native

## 📂 Struktur Project

```text
/
├── index.html        # Entry Point Aplikasi
├── css/
│   └── style.css     # Styling Peta & Popup
└── js/
    ├── main.js       # Main Module Aggregator
    ├── config.js     # Konfigurasi URL Backend & Map Center
    ├── controller.js # Logic Controller (Fetch Data & Render Map)
    └── template.js   # UI Components (Popup Template)
```

Cara Instalasi & Penggunaan
Clone Repository

Bash
git clone [https://github.com/DwiFirdaus08/gis-ctf.git](https://github.com/DwiFirdaus08/gis-ctf.git)
Serve Application Karena menggunakan ES6 Modules, aplikasi ini harus dijalankan via HTTP Server (bukan double click file://).

VS Code: Gunakan ekstensi Live Server.

Terminal: python -m http.server

🔗 Deployment
Project ini di-deploy menggunakan ekosistem:

Frontend Host: Pingbox (n0z0.if.co.id/pingbox)

DNS: Alodek (Subdomain routing)
