# TODO_MANUAL.md — Daftar Item yang Perlu Diisi Manusia (`[ISI]`)

Sesuai aturan **R1.4**, **R10.5**, **R10.6**, dan **R12.7**, berikut adalah daftar hal yang menggunakan *placeholder* bertanda jelas dan perlu dilengkapi sebelum pengumpulan akhir:

1. **Foto & Identitas Dosen Pengampu di Layar About (`assets/photos/dosen_harits.png` & `data/credits.json`)**:
   - `[ISI]`: Ganti file `assets/photos/dosen_harits.png` dengan foto persegi Pak Harits (minimal `512 x 512 px`) setelah memastikan izin penggunaan foto beliau (**R10.6**).
   - `[ISI]`: Buka `data/credits.json` pada bagian `"lecturer"`, lalu isi nama lengkap beserta gelar **Pak Harits** dan **Nama Mata Kuliah** yang diampu.
2. **Konfirmasi Asal-Usul & Lisensi Aset Lama di `CREDITS.md` (R10.5)**:
   - `[ISI]`: Isi sumber/pembuat asli atau alat pembuat (misalnya Blender / Blockbench / Meshy AI / Tripo3D beserta tanggal pembuatan) untuk 4 model karakter `.glb` (`glen.glb`, `jihan.glb`, `indi.glb`, `bandit.glb`) di dalam tabel `CREDITS.md`.
   - `[ISI]`: Pastikan izin penggunaan foto ketiga anggota pengembang (`assets/photos/member_1.png` s/d `member_3.png`).
3. **Ekspor Biner `.wasm` / `.pck` dari Editor Godot 4.7 Lokal (Opsional bila mengunggah ulang)**:
   - Preset ekspor Web sudah disiapkan di `export_presets.cfg` (`build/web/index.html`, *Thread Support* nonaktif, renderer `gl_compatibility`). Jika melakukan perubahan aset `.png` atau `.glb` di komputer lokal, jalankan **Project -> Export -> Web -> Export Project** di Godot 4.7.
