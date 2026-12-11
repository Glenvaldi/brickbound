# Brickbound: Network Island — Edisi Revisi Di Tempat (Godot 4.7)

Game edukasi petualangan 3D bergaya mainan balok untuk mata kuliah **Pemrograman Jaringan** (Kelompok 2 — Offering 2024 B).

## Identitas Tim Pengembang & Dosen Pengampu
- **Dosen Pengampu**: Harits Ar Rosyid, S.T., M.T., Ph.D.
- **Anggota 1 (Player)**: **GLENVALDI FELIX TANTOKO** (`240533601709`) — `res://assets/photos/member_1.png` — `res://assets/models/player.glb`
- **Anggota 2 (Diselamatkan di Level A)**: **JIHAN HISANAH ZAKIYAH** (`240533601422`) — `res://assets/photos/member_2.png` — `res://assets/models/jihan.glb`
- **Anggota 3 (Diselamatkan di Level B)**: **INDI RAHMA ANGELY** (`240533602458`) — `res://assets/photos/member_3.png` — `res://assets/models/indi.glb`

## Cara Menjalankan Project
1. Buka **Godot Engine 4.3 / 4.4 / 4.7**.
2. Klik **Import** dan pilih file `project.godot` di dalam folder `Brickbound_Network_Island_Fixed`.
3. Tekan **F5** (Run Project) untuk memulai dari `res://ui/splash_intro.tscn` -> `res://ui/main_menu.tscn` -> `res://scenes/main.tscn`.

## Scene Diagnostik & Pengujian
- **Inspeksi Karakter & Animasi (`res://scenes/model_test.tscn`)**: Menampilkan keempat karakter (`Glenvaldi`, `Jihan`, `Indi`, `Bandit`) dengan tombol uji `1. Idle`, `2. Jalan`, `3. Serang`, `4. Lompat`, `5. Selebrasi`, `6. Kalah (Die)`, serta tombol `[F3] Debug Overlay`.
- **Pameran 19 Aset Jaringan 3D (`res://scenes/network_gallery.tscn`)**: Menampilkan seluruh 19 objek jaringan 3D di atas panggung dengan tombol toggle status LED (Hijau / Merah LOS).
- **Overlay Debug 3D di Dalam Game (`[F3]`)**: Tekan `F3` kapan saja saat bermain untuk melihat status GLB vs placeholder, daftar anak `AnimPivot`, 6 bagian tubuh (`T/H/AL/AR/LL/LR`), state animasi & kecepatan, posisi Y kaki vs lantai, serta FPS & estimasi segitiga.

## Sistem Saklar Fitur (`res://data/features.json` & Autoload `FeatureFlags`)
Seluruh penyederhanaan dilakukan tanpa menghapus script atau scene lama. Untuk menyalakan kembali fitur lama, ubah nilai `false` menjadi `true` di `res://data/features.json`:
- `shop`: Toko Tekno & mata uang Koin/Kabel
- `skills_hotbar`: 3 slot skill hotbar (`[1]`, `[2]`, `[3]`) & peti skill
- `fury_turbo`: Bar Bandwidth/Fury & mode Turbo `[F]`
- `kp_rank`: Bar Knowledge Point (KP) & Rank Teknisi
- `bandwidth`: Indikator Bandwidth
- `boosters`: Slot Booster `[B]`
- `golden_chips` / `golden_bricks`: Koleksi keping emas
- `minimap_radar`: Radar minimap & peta `[M]`
- `achievements`: Toast pencapaian
- `dodge_parry_combo`: Dodge `[K]`, Parry, & kombo 3-hit
- `data_pack_requirement`: Syarat mengumpulkan Paket Data sebelum membuka Build Pad
- `key_and_gate_chain`: Syarat mencari Kunci Jembatan manual
- `enemy_variety`: 8 varian musuh penuh (bila `false`, disederhanakan menjadi 2 varian: Bandit Paket Jahat & Bandit Komandan + Boss Raja Hacker)
- `animated_loading`: Layar pemuatan beranimasi di Splash
- `ending_cinematic`: Panggung sinematik 3D akhir permainan
