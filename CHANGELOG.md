# CHANGELOG — Brickbound: Network Island (Revisi Di Tempat / In-Place)

## [Revisi In-Place — Langkah 0 s/d Langkah 8]
- **Langkah 0 (`step-0-audit`)**: Menambahkan `AUDIT.md` yang memetakan seluruh scene, script, autoload, jumlah segitiga `.glb`, dan akar masalah karakter melayang/kaku.
- **Langkah 1 (`step-1-character-animation`)**:
  - Memperbaiki `scripts/model_fitter.gd` agar memanggil `parent_pivot.remove_child(child)` sebelum `child.queue_free()`, sehingga `refresh_rig_limbs()` pada `MinifigAnimator` selalu mengikat 6 bagian tubuh (`Torso`, `Head`, `ArmL`, `ArmR`, `LegL`, `LegR`) dari model aktif.
  - Memperbaiki `scripts/enemy_bandit.gd` dan `scripts/boss_king.gd` agar skala tinggi karakter diteruskan langsung ke `instantiate_and_fit()` sehingga telapak kaki selalu menapak rata di `y = 0`.
  - Menyesuaikan formula ayunan langkah bipedal `cos(_walk_phase * 2.0)` di `scripts/minifig_animator.gd` dan menambahkan overlay diagnostik `[F3]` (`DebugOverlay3D`) serta tombol `6. Kalah (Die)` di `scripts/model_test.gd`.
  - Memperbaiki bug penguncian pemain di `scripts/round_manager.gd:_on_intro_card_closed()`.
- **Langkah 2 (`step-2-feature-flags`)**: Menambahkan `data/features.json` dan autoload `FeatureFlags` (`scripts/feature_flags.gd`) dengan 16 saklar fitur (default `false`) tanpa menghapus file lama.
- **Langkah 3 (`step-3-objective-tracker-beacon`)**: Menambahkan daftar `objectives[]` per level di `data/levels.json` serta `scripts/objective_tracker.gd` dengan 3D Beacon cahaya vertikal dan penanda jarak `Label3D`.
- **Langkah 4 (`step-4-clean-hud-ui`)**: Menyederhanakan `scripts/hud.gd` menjadi 6 elemen inti saat saklar fitur mati, menerapkan aturan 1 modal aktif (`close_all_modals()`), prompt kontekstual `[E]`, Toast tunggal tidak menumpuk, dan skrip uji `tests/ui_screenshot_test.gd`.
- **Langkah 5 (`step-5-interactive-work-modes`)**: Memperbarui `scripts/network_builder.gd`, `scripts/boss_king.gd`, dan `scripts/quiz_modal.gd` di tempat untuk mendukung 9 Tiket Kerja interaktif (5A Wiring, 5B Troubleshoot LOS & Ping, 5C Packet Visualizer Hub vs Switch & Tabel MAC + Ganti Kabel Port 4, 5D Terminal IP, DHCP, Perbaikan Subnet PC-3 & Wi-Fi WPA2) serta Panel Firewall Rules 2 Fase (66% HP & 33% HP) pada Boss Raja Hacker dan Ujian Singkat 11 Soal (3+4+4).
- **Langkah 6 (`step-6-network-3d-assets`)**: Menambahkan `scripts/network_assets_3d.gd`, 19 scene `.tscn` di `res://scenes/network/`, `res://scenes/network_gallery.tscn`, dan 28 ikon SVG di `res://assets/icons/`.
- **Langkah 7 (`step-7-data-consistency`)**: Menyeragamkan logo `logo_brickbound.png`, ukuran mosaic `8x8` (`mosaic_grid_size: 8`), urutan penyelamatan (`Level A = Jihan`, `Level B = Indi`, `Level C = seluruh tim berkumpul`), dan model utama pemain `res://assets/models/player.glb`.
