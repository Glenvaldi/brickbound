# CREDITS.md — Daftar Pengembang, Dosen Pengampu, & Lisensi Seluruh Aset

## 1. Tim Pengembang & Dosen Pengampu

| Peran | Nama | NIM / Keterangan | File Foto |
| :--- | :--- | :--- | :--- |
| Lead Game Designer & Gameplay Programmer | **Glenvaldi Felix Tantoko** | `240533601709` | `assets/photos/member_1.png` (Atas izin pemilik) |
| Systems, Economy & Network Puzzle Programmer | **Jihan Hisanah Zakiyah** | `240533601422` | `assets/photos/member_2.png` (Atas izin pemilik) |
| 3D World, UI/UX & Educational Content Designer | **Indi Rahma Angely** | `240533602458` | `assets/photos/member_3.png` (Atas izin pemilik) |
| Dosen Pengampu | **Pak Harits — `[ISI: Nama Lengkap dan Gelar Dosen]`** | Dosen Pengampu `[ISI: Nama Mata Kuliah]` | `assets/photos/dosen_harits.png` (Placeholder siluet / atas izin beliau) |

## 2. Tabel Lisensi Seluruh Aset di Dalam Project (R10.4)

| Aset | File | Pembuat / Sumber | URL Sumber | Lisensi | Perubahan yang Dilakukan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Game Engine | Godot Engine 4.7 | Godot Engine Contributors | https://godotengine.org | MIT License | Konfigurasi `gl_compatibility` Web |
| Font Utama UI | `assets/fonts/BrickArcade-Black.ttf` | Rasmus Andersson (Inter Display ExtraBold) | https://rsms.me/inter/ | SIL Open Font License 1.1 (OFL) | Subset Latin & konversi kurva TrueType (`Cu2QuPen`) |
| Model 3D Karakter Pemain & Tim | `assets/models/glen.glb`, `jihan.glb`, `indi.glb` | Tim Pengembang / `[ISI: Alat / Sumber Pembuatan Model]` | Lokal Proyek (`[ISI]`) | Buatan Sendiri / Bebas Pakai Proyek Akademik | Deduplikasi `player.glb` ke `glen.glb` (-4,5 MB) & rig 6-sendi |
| Model 3D Musuh & Raja Hacker | `assets/models/bandit.glb` | Tim Pengembang / `[ISI: Alat / Sumber Pembuatan Model]` | Lokal Proyek (`[ISI]`) | Buatan Sendiri / Bebas Pakai Proyek Akademik | Recolor material untuk 8 tipe gangguan jaringan & Boss |
| Ikon Perangkat Jaringan (10 Ikon) | `assets/textures/icon_dev_*.png` (`isp`, `modem`, `switch`, `hub`, `router`, `ap`, `pc`, `laptop`, `utp`, `fiber`) | Tim Pengembang (Prosedural Python Pillow) | Dibuat langsung di repositori ini | CC0 1.0 Universal (Buatan Sendiri) | Desain datar bergaya balok 128x128 px |
| Ikon Booster & Kabel Fiber | `assets/textures/icon_cable_fiber.png`, `icon_booster_fiber.png`, `icon_booster_shield.png` | Tim Pengembang (Prosedural Python Pillow) | Dibuat langsung di repositori ini | CC0 1.0 Universal (Buatan Sendiri) | Desain ikon 128x128 px |
| Potret Dialog NPC & Boss | `assets/textures/card_teknisi.png`, `card_hacker.png`, `card_glen.png`, `card_jihan.png`, `card_indi.png` | Tim Pengembang | Dibuat langsung di repositori ini | CC0 1.0 Universal (Buatan Sendiri) | Potret dialog 256x256 px |
| Logo & Pratinjau 3 Level | `assets/textures/logo_brickbound.png`, `preview_level_a.png`, `preview_level_b.png`, `preview_level_c.png` | Tim Pengembang | Dibuat langsung di repositori ini | CC0 1.0 Universal (Buatan Sendiri) | Banner 640x360 px untuk Level Select |
| Ikon HUD & Bintang | `assets/textures/icon_*.png` (`heart`, `coin`, `block`, `key`, `star`, `skill`, `role`) | Tim Pengembang | Dibuat langsung di repositori ini | CC0 1.0 Universal (Buatan Sendiri) | Ikon UI HUD |
| Musik Latar (3 Layer BGM) | `assets/audio/bgm_adventure.wav`, `bgm_combat.wav`, `bgm_boss.wav` | Tim Pengembang (Prosedural Synth) | Dibuat langsung di repositori ini | CC0 1.0 Universal (Buatan Sendiri) | Loop stereo 44.1 kHz |
| 10 SFX Edukasi & Jaringan Baru | `assets/audio/sfx_ping.wav`, `sfx_cable_connect.wav`, `sfx_cable_wrong.wav`, `sfx_quiz_correct.wav`, `sfx_quiz_wrong.wav`, `sfx_dialogue_blip.wav`, `sfx_level_unlock.wav`, `sfx_shop_buy.wav`, `sfx_booster_use.wav`, `sfx_codex_unlock.wav` | Tim Pengembang (Prosedural Synth) | Dibuat langsung di repositori ini | CC0 1.0 Universal (Buatan Sendiri) | Mono 44.1 kHz < 1 detik, puncak -3 dB |
| 17 SFX Aksi & Pergerakan | `assets/audio/sfx_jump.wav`, `sfx_step.wav`, `sfx_dodge.wav`, `sfx_hit.wav`, `sfx_coin.wav`, dll. | Tim Pengembang (Prosedural Synth) | Dibuat langsung di repositori ini | CC0 1.0 Universal (Buatan Sendiri) | Variasi pitch di `sound_manager.gd` |
| Shader Air Pulau | `assets/shaders/water_wave.gdshader` | Tim Pengembang | Dibuat langsung di repositori ini | MIT / CC0 (Buatan Sendiri) | Kompatibel `gl_compatibility` |
