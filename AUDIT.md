# AUDIT TEKNIS: BRICKBOUND: NETWORK ISLAND (LANGKAH 0)

## 1. Peta Scene ke Script (`res://scenes/` & `res://ui/`)

| Scene Path | Script Utama | Peran dalam Alur |
| :--- | :--- | :--- |
| `res://scenes/splash_intro.tscn` | `res://scripts/splash_intro.gd` (+ `animated_loading_screen.gd`) | Layar pembuka & loading awal menuju `main_menu.tscn`. |
| `res://scenes/main_menu.tscn` | `res://scripts/main_menu.gd` | Menu utama, pilih level (A/B/C), pengaturan, & akses Codex. |
| `res://scenes/main.tscn` | `res://scripts/round_manager.gd` | Scene utama permainan yang memuat `LevelIsland`, `Player`, `HUD`, dan `UILayer`. |
| `res://scenes/level_island.tscn` | `res://scripts/level_island.gd` (+ `island_village_builder.gd`, `world_builders.gd`) | Geometri pulau 84x84, sungai, jembatan, bangunan, `BuildPad`, `Mosaic`, & `Cage`. |
| `res://scenes/player.tscn` | `res://scripts/player.gd` (+ `minifig_animator.gd`, `camera_rig.gd`) | Karakter utama pemain (`CharacterBody3D`), kamera third-person, dan animasi 6-sendi. |
| `res://scenes/enemy_bandit.tscn` | `res://scripts/enemy_bandit.gd` (+ `minifig_animator.gd`) | Musuh bandit (`CharacterBody3D`) dengan AI patrol/chase/attack dan drop item. |
| `res://scenes/friend.tscn` | `res://scripts/friend_follower.gd` (+ `minifig_animator.gd`) | Teman pendamping (Jihan & Indi) yang mengikuti riwayat posisi pemain. |
| `res://scenes/build_pad.tscn` | `res://scripts/build_pad.gd` | Area interaksi `[E]` untuk memulai Network Builder / Mosaic. |
| `res://scenes/mosaic.tscn` | `res://scripts/mosaic.gd` | Papan susun balok 3D setelah Network Builder selesai. |
| `res://scenes/cage.tscn` | `res://scripts/cage.gd` | Kandang tempat Jihan (Level A) dan Indi (Level B) dibebaskan. |
| `res://scenes/model_test.tscn` | `res://scripts/model_test.gd` | Scene uji coba keempat model `.glb` (`player`, `jihan`, `indi`, `bandit`) beserta animasi. |
| `res://scenes/ending_cinematic.tscn` | `res://scripts/ending_cinematic.gd` | Cutscene transisi menuju layar `MeetTheTeam` / `EndingCredits`. |
| `res://ui/hud.tscn` | `res://scripts/hud.gd` | HUD penjelajahan dan induk modal (`CodexModal`, `QuizModal`, `NetworkBuilder`, `TechShopModal`). |
| `res://ui/intro_card.tscn` | `res://scripts/intro_card.gd` | Kartu briefing pembuka setiap level. |
| `res://ui/member_card.tscn` | `res://scripts/member_card.gd` | Kartu hasil level selesai, rating bintang, & profil anggota yang diselamatkan. |
| `res://ui/pause_menu.tscn` | `res://scripts/pause_menu.gd` | Menu jeda (`[Esc]`). |
| `res://ui/game_over.tscn` | `res://scripts/game_over.gd` | Layar Game Over (lanjut dari checkpoint atau ulangi). |
| `res://ui/meet_the_team.tscn` | `res://scripts/meet_the_team.gd` | Layar profil 3 anggota tim saat tamat. |
| `res://ui/ending_credits.tscn` | `res://scripts/ending_credits.gd` | Layar kredit akhir dan diorama 3D. |

---

## 2. Daftar Sistem & Status Pemakaian Nyata di Kode

| Nama Sistem | File Terkait | Dipakai di Alur Utama? | Keterangan Audit |
| :--- | :--- | :--- | :--- |
| **Inti Gerak & Kamera 3D** | `player.gd`, `camera_rig.gd` | **Ya (Inti)** | Berfungsi, namun terkunci di awal akibat bug `_on_intro_card_closed()` di `round_manager.gd`. |
| **Fitting & Animasi 6-Sendi** | `model_fitter.gd`, `minifig_animator.gd` | **Ya (Inti)** | Memiliki 3 bug penyebab karakter tampak melayang & tidak berjalan (lihat Bagian 4 di bawah). |
| **Network Builder (Modal 2D)** | `network_builder.gd`, `build_pad.gd` | **Ya (Inti)** | Terpanggil dari `BuildPad`, namun masih sederhana dan mensyaratkan 12–20 Paket Data + seluruh musuh habis. |
| **Terminal Kuis** | `quiz_terminal.gd`, `quiz_modal.gd` | **Ya (Inti)** | Terpanggil di `QuizTerminal` (`z = -20.5`) dan saat perisai Boss aktif. |
| **Codex / Buku Panduan `[H]`** | `codex_modal.gd`, `data/codex.json` | **Ya (Inti)** | Menampilkan 15 kartu perangkat jaringan dan tabel kontrol. |
| **Penyelamatan Teman & Follower** | `cage.gd`, `friend_follower.gd`, `mosaic.gd` | **Ya (Inti)** | Berjalan setelah `BuildPad` selesai. Ukuran mosaic saat ini 16/24/32 (terlalu besar). |
| **Boss Raja Hacker** | `boss_king.gd`, `data/bosses.json` | **Ya (Level C)** | Aktif di Level 3, namun perisai masih memakai kuis pilihan ganda biasa, bukan Panel Aturan Firewall. |
| **Kunci Jembatan & Gerbang** | `bridge_gate.gd`, `pickup.gd` | **Sampingan (Membingungkan)** | Menambah syarat bertumpuk dengan Paket Data dan Bandit. |
| **Toko Teknisi (`TechShopModal`)** | `tech_shop_modal.gd` | **Sampingan (Berlebihan)** | Menambah 3 mata uang (Koin, Kabel Fiber, Chip Emas), barter, dan kosmetik topi yang memecah fokus belajar. |
| **Skill Peti (1/2/3), Bandwidth & Fury** | `skill_chest.gd`, `player.gd`, `hud.gd` | **Sampingan (Berlebihan)** | Menambah 4 tombol dan 2 bar ekstra di HUD yang tidak berkaitan langsung dengan kompetensi jaringan. |
| **KP & Rank Teknisi** | `game_state.gd`, `hud.gd` | **Sampingan (Berlebihan)** | Bar tambahan di kiri atas HUD yang membuat tampilan penuh. |
| **Minimap Radar & Full Map** | `minimap_radar.gd`, `hud.gd` | **Sampingan (Berlebihan)** | Memenuhi pojok kanan atas HUD; lebih efektif diganti dengan Pelacak Tujuan + Beacon 3D. |
| **8 Variasi Musuh (`archer`, `ninja`, `healer`, `sniper`, `bomber`, `brute`)** | `enemy_bandit.gd`, `data/enemies.json` | **Sampingan (Berlebihan)** | Membuat layar terlalu ramai dan menurunkan FPS karena tiap model `.glb` berukuran ~150k segitiga. |
| **Golden Bricks & Achievements** | `pickup.gd`, `data/achievements.json` | **Sampingan** | Koleksi opsional yang menambah tumpukan toast di layar. |

---

## 3. Rantai Tujuan Tiap Level di Kode Saat Ini (`round_manager.gd` & `build_pad.gd`)

1. Saat `main.tscn` dimuat, `round_manager.gd:_ready()` mengunci pemain (`GameState.is_player_locked = true`) dan menampilkan `IntroCard`.
2. **BUG BLOCKER di `round_manager.gd:64` (`_on_intro_card_closed`)**: Saat tombol Mulai pada `IntroCard` ditekan, fungsi `_on_intro_card_closed()` kembali memanggil `intro_card.show_player_intro(...)` dan membiarkan `GameState.is_player_locked = true`, sehingga pemain terkunci di tempat!
3. Setelah `IntroCard` ditutup (bila tidak terkunci), pemain berada di Selatan (`z = 28.0`) dan menghadapi syarat yang bertumpuk tanpa urutan pemandu:
   - Harus mengalahkan Bandit Pembawa Kunci (`commander`) untuk mengambil `key` agar `BridgeGate` (`z = 3.2`) terbuka.
   - Harus mengalahkan **100% bandit di seluruh pulau** (`GameState.bandits_remaining == 0`) DAN mengumpulkan **12/16/20 Paket Data** (`GameState.blocks >= req`) karena `build_pad.gd:46-54` menolak interaksi `[E]` jika salah satu belum terpenuhi.
   - `QuizTerminal` (`z = -20.5`) dapat diakses kapan saja di Utara tanpa terhubung ke urutan misi utama.
   - Setelah `BuildPad` (`z = -21.5`) selesai, `network_puzzle_finished` memicu `_on_mosaic_completed()` -> membuka `Cage` (di Level A & B) atau langsung menyelesaikan level (di Level C).

---

## 4. Temuan Diagnosis Karakter Melayang, Animasi, & Performa Segitiga

1. **Bug `model_fitter.gd:22` (`queue_free()` tanpa `remove_child()`)**:
   - Pada `enemy_bandit.gd`, `props.add_child(b)` memanggil `_ready() -> _apply_archetype_config() -> ModelFitter.instantiate_and_fit()`, lalu baris berikutnya `b.setup_enemy(...)` memanggil `_apply_archetype_config()` untuk kedua kalinya di frame yang sama.
   - Karena `ModelFitter.instantiate_and_fit()` hanya memanggil `child.queue_free()` tanpa `parent_pivot.remove_child(child)`, node `CharacterModel` pertama masih berada di dalam `AnimPivot` saat `refresh_rig_limbs()` (`find_child("ArmL", true, false)`) dijalankan. Akibatnya `_arm_l`, `_arm_r`, `_leg_l`, `_leg_r` mengikat ke node lama yang dihapus pada akhir frame, sehingga lengan dan kaki tidak berayun!
2. **Bug `enemy_bandit.gd:82` (`model_node.scale *= scale` Setelah `fit_model`)**:
   - Mengubah `model_node.scale` setelah `fit_model()` menghitung `model_node.position.y` menggeser titik telapak kaki menjauh dari `y = 0`.
3. **Geometri Ayunan Kaki & Fase Bobbing (`minifig_animator.gd:113`)**:
   - Pada fase berjalan, `hop = absf(sin(_walk_phase)) * walk_bob_height` mengangkat badan ke atas (`+0.065m`) tepat saat sudut ayun kaki mencapai puncak `30°` (di mana ujung kaki secara trigonometri naik `L * (1 - cos 30°) ≈ +0.064m`), sehingga telapak kaki terangkat `~13 cm` di udara dan tampak melayang.
4. **Beban Segitiga Model `.glb`**:
   - Hasil pembacaan buffer GLTF: `player.glb` = **151.430 segitiga**, `jihan.glb` = **146.369 segitiga**, `indi.glb` = **146.583 segitiga**, `bandit.glb` = **163.226 segitiga**.
   - Di Level 1 (1 pemain + 8 bandit = 9 karakter) total beban mencapai **~1,45 juta segitiga**; di Level 3 (1 pemain + 2 teman + 13 musuh = 16 karakter) mencapai **~2,55 juta segitiga**.

---

## 5. Tabel Keputusan Sistem

| Sistem | Keputusan | Tindakan pada Langkah Berikutnya |
| :--- | :--- | :--- |
| **Inti Karakter, Kamera, & Animasi 6-Sendi** | **PERBAIKI** | Perbaiki `model_fitter.gd`, `minifig_animator.gd`, tambah overlay debug `[F3]`, dan perbaiki `model_test.tscn` (Langkah 1). |
| **Alur Tujuan & Beacon Penunjuk Target** | **PERBAIKI** | Tambahkan `ObjectiveTracker` di HUD dan Beacon 3D berjarak sesuai `objectives[]` di `levels.json` (Langkah 3). |
| **Layout HUD & Tumpukan Modal** | **PERBAIKI** | Rapikan `hud.tscn` & `hud.gd` berbasis Container (6 elemen Bagian 3.2) dan satu modal aktif pada satu waktu (Langkah 4). |
| **Network Builder (Misi Praktik) & Perisai Boss** | **PERBAIKI** | Upgrade `network_builder.gd` dengan 5A Wiring, 5B Troubleshoot+Ping, 5C Packet Visualizer, 5D Terminal IP & AP, dan 5E Panel Aturan Firewall Boss (Langkah 5). |
| **Aset Perangkat Jaringan 3D & Galeri** | **PERBAIKI (TAMBAH)** | Buat factory `scripts/network_assets_3d.gd`, simpan scene di `res://scenes/network/`, dan buat `res://scenes/network_gallery.tscn` (Langkah 6). |
| **Codex (15 Kartu), Kuis Akhir Level, Save/Bintang** | **PERTAHANKAN** | Pertahankan sistem yang sudah stabil; sesuaikan jumlah soal ujian akhir level (3, 4, 4 soal). |
| **Toko (`shop`), Skill Hotbar (`skills_hotbar`), Fury (`fury_turbo`), KP/Rank (`kp_rank`), Bandwidth (`bandwidth`), Booster (`boosters`), Chip/Golden Brick, Minimap (`minimap_radar`), Achievements, Dodge/Parry/Combo, Syarat Paket Data (`data_pack_requirement`), Kunci & Gerbang Lama (`key_and_gate_chain`), Variasi Musuh (`enemy_variety`), Loading Animasi (`animated_loading`), Ending Cinematic (`ending_cinematic`)** | **SEMBUNYIKAN LEWAT SAKLAR** | Dikendalikan oleh `data/features.json` dan autoload `FeatureFlags` (default `false`, dapat dinyalakan kembali kapan saja tanpa error — Langkah 2). |
