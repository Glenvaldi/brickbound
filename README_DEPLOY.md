# README_DEPLOY.md — Panduan Ekspor & Deploy Web (`build/web/`)

## 1. Cara Menjalankan Build Web Secara Lokal (R11.4)

Jangan membuka `index.html` langsung lewat protokol `file://` karena browser modern memblokir pemuatan WebAssembly/fetch dari `file://`. Gunakan server HTTP lokal:

```bash
cd build/web
python3 -m http.server 8000
```

Lalu buka **`http://localhost:8000`** di **Google Chrome** atau **Mozilla Firefox**.

## 2. Cara Ekspor Ulang dari Godot Engine 4.7

1. Buka `project.godot` di **Godot Engine 4.7**.
2. Buka menu **Project -> Export...** dan pilih preset **Web** (sudah terkonfigurasi di `export_presets.cfg` dengan `gl_compatibility`, *Thread Support* nonaktif, dan target `build/web/index.html`).
3. Klik **Export Project...** lalu simpan ke `build/web/index.html`.

## 3. Cara Upload ke Webhost Kampus / Itch.io (R11.11)

- Gunakan file **`brickbound-web.zip`** yang sudah disiapkan (seluruh isi folder `build/web/` berada langsung di akar ZIP dengan `index.html` di root).
- Pastikan web server kampus melayani ekstensi `.wasm` dengan MIME type `application/wasm`. Karena *Thread Support* dinonaktifkan (standar Godot 4.3+), game **tidak memerlukan** header `Cross-Origin-Opener-Policy` (COOP) / `Cross-Origin-Embedder-Policy` (COEP) khusus sehingga langsung berjalan di semua webhost standar maupun Itch.io.
