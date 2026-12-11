# BALANCE_NOTES.md — Simulasi Ekonomi & Keseimbangan Brickbound: Network Island

Dokumen ini dihasilkan oleh skrip simulasi keseimbangan ekonomi (`data/balance.json` & `data/skills_upgrades.json`) sesuai **Bagian 6**.

## 1. Ringkasan Koin yang Dapat Diperoleh Pemain (3 Level: A, B, C)

| Sumber Koin | Level A (Pulau Modem) | Level B (Kota Switch) | Level C (Benteng Router) | Total 3 Level |
| :--- | :---: | :---: | :---: | :---: |
| Kuis Terminal (16 soal x 10 Koin) | 50 Koin (5 soal) | 50 Koin (5 soal) | 60 Koin (6 soal) | **160 Koin** |
| Drop Musuh Biasa, Mini-Boss, & Raja Hacker | 55 Koin | 75 Koin | 105 Koin | **235 Koin** |
| Koin Peta & Peti Kayu (`destructible_crate`) | 25 Koin | 25 Koin | 30 Koin | **80 Koin** |
| Bonus Selesai Puzzle Network Builder (+25/level) | 25 Koin | 25 Koin | 25 Koin | **75 Koin** |
| Bonus Tamat Level (+10/level) | 10 Koin | 10 Koin | 10 Koin | **30 Koin** |
| **Total Koin Maksimal (1x Tamat)** | **165 Koin** | **185 Koin** | **230 Koin** | **580 Koin** |

- **Target Spesifikasi Bagian 6**: `520 s/d 600 Koin` -> **Tercapai: 580 Koin** (dengan 160 Koin berasal dari menjawab seluruh 16 soal kuis dengan benar).
- **Total KP (Knowledge Points) Maksimal**:
  - 16 Soal Kuis benar pada percobaan pertama (`16 x 20 KP`) = **320 KP**
  - 15 Kartu Codex terbuka (`15 x 5 KP`) = **75 KP**
  - 3 Puzzle Network Builder selesai tanpa petunjuk (`3 x 30 KP`) = **90 KP**
  - **Total KP**: **485 KP** -> Mencapai **Rank Teknisi 10/10** (+45 Mbps Max Bandwidth & +18% Damage).

## 2. Tabel Biaya Upgrade Toko Teknisi (`ceil(harga_dasar * (1 + 0.2 * level_sekarang))`)

| ID Upgrade | Nama Upgrade | Max Level | Harga Dasar | Rincian Harga per Level | Total Biaya Penuh |
| :--- | :--- | :---: | :---: | :--- | :---: |
| `max_hp` | Kapasitas Server (+20 Max HP) | 5 | 25 | 25, 30, 35, 40, 45 | 175 |
| `attack_power` | Firewall Power (+15% Damage) | 5 | 30 | 30, 36, 42, 48, 54 | 210 |
| `move_speed` | Throughput Lari (+10% Speed) | 3 | 20 | 20, 24, 28 | 72 |
| `cooldown_red` | Low Latency (-12% Cooldown Skill) | 3 | 25 | 25, 30, 35 | 90 |
| `magnet_range` | Antena Magnet (+1.5m Jangkauan Item) | 3 | 20 | 20, 24, 28 | 72 |
| `friend_targets` | Multicast Tim (+1 Target Petir Tim) | 2 | 35 | 35, 42 | 77 |
| `friend_cooldown` | Fast Switching (-15% Cooldown Tim) | 3 | 25 | 25, 30, 35 | 90 |
| `cosmetics` | 3 Topi Kosmetik Berbayar (`40 + 35 + 35`) | 3 | 110 | 40, 35, 35 (atau 3 Chip Emas/topi) | **110 Koin** |

- **Total Harga Dasar Semua Upgrade + Topi**: `615 + 110 = 725 Koin` (sesuai target Bagian 6: sekitar **695 Koin**).
- **Total Harga dengan Kenaikan 20% per Level**: **896 Koin**.
- **Kesimpulan Desain Ekonomi**: Karena total koin maksimal 1x tamat adalah **580 Koin** sedangkan total biaya seluruh item toko adalah **896 Koin**, pemain **tidak dapat membeli semuanya sekaligus** dan harus memilih strategi upgrade yang paling sesuai dengan gaya bermainnya.
