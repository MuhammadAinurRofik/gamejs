# 🕹️ Web Arcade Hub & Mini Games

Koleksi game berbasis web interaktif (2D & 3D) yang dibangun menggunakan **HTML5, CSS3, JavaScript**, dan **Three.js**. Proyek ini menghadirkan pengalaman bermain langsung di browser—mulai dari dunia *sandbox* 3D bergaya Minecraft sebagai *hub* utama hingga berbagai mini-game klasik yang mendukung perangkat **Desktop** maupun **Mobile**.

![Minicraft Arcade Hub](images/Screenshot%202026-09-23%20094752.png)

---

## 🎮 Daftar Game

| No | Nama Game | Genre / Gaya | Fitur Utama | Direktori / File |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Minicraft (Arcade Hub)** | 3D Sandbox / Hub | Dunia *voxel* 3D, mode terbang, bangun & hancurkan blok, pintu portal menuju *Arcade Hub*, serta kontrol *joystick* layar sentuh untuk mobile. | `index.html` |
| 2 | **Arcade Game List** | Menu Utama | Halaman pemilihan game bergaya retro *pixel-art* dengan efek layar CRT. | `gamelist.html` |
| 3 | **Matching String** | Edukasi / Puzzle Kata | Permainan menyusun huruf acak untuk menjawab pertanyaan seputar perintah dasar **SQL** (terdiri dari 3 level). | `matching_string/` |
| 4 | **Maze Runner 3D** | 3D FPS / Labirin | Menjelajahi labirin 3D gelap dengan pencahayaan dinamis, menembak monster, dan menyelesaikan tantangan hingga **7 Level**. | `maze_runner/` |
| 5 | **Super Mario 64 Style** | 3D Platformer | Petualangan platformer 3D lengkap dengan koleksi koin, rintangan musuh, dan sistem skor (**2 Level**). | `super_mario/` |
| 6 | **Space Defender** | 2D Space Shooter | Pertempuran luar angkasa dengan pilihan 3 pesawat unik (*Striker, Tanker, Speeder*), 3 tingkat kesulitan, dan pertarungan melawan *Boss*. | `space_defender.html` |

---

## 📸 Tangkapan Layar (Screenshots)

### 1. Minicraft (3D Sandbox & Arcade Hub)
| Menu Utama | Panduan Kontrol | Gameplay Dunia 3D |
| :---: | :---: | :---: |
| ![Menu Minicraft](images/Screenshot%202026-09-23%20094752.png) | ![Cara Bermain](images/Screenshot%202026-09-23%20094808.png) | ![Gameplay Minicraft](images/Screenshot%202026-09-23%20095157.png) |

### 2. Arcade Game List (Select Game)
![Select Game](images/Screenshot%202026-09-23%20095230.png)

### 3. Space Defender
| Pilih Karakter Pesawat | Pilih Level & Boss | Pertempuran Boss UFO |
| :---: | :---: | :---: |
| ![Pilih Karakter](images/Screenshot%202026-09-23%20095249.png) | ![Pilih Level](images/Screenshot%202026-09-23%20095300.png) | ![Gameplay Space Defender](images/Screenshot%202026-09-23%20095349.png) |

### 4. Mini Games Lainnya
| Maze Runner 3D | Super Mario 64 Style | Matching String (SQL Quiz) |
| :---: | :---: | :---: |
| ![Maze Runner 3D](images/Screenshot%202026-09-23%20095444.png) | ![Super Mario 3D](images/Screenshot%202026-09-23%20095541.png) | ![Matching String](images/Screenshot%202026-09-23%20095604.png) |

---

## ✨ Fitur Unggulan

- **Multi-Platform (Desktop & Mobile Ready):** Deteksi perangkat otomatis yang menyesuaikan kontrol permainan—menggunakan *Keyboard & Mouse* (WASD, Pointer Lock) di PC, serta *Virtual Joystick* dan tombol aksi layar sentuh di perangkat mobile.
- **Grafis 3D Berbasis Web:** Menggunakan **Three.js** dan **Simplex Noise** untuk merender dunia 3D, pencahayaan (*shadow mapping*), dan pergerakan kamera *first-person* maupun *third-person* tanpa memerlukan instalasi tambahan.
- **Tanpa Build Tools (Zero-Dependency Setup):** Seluruh proyek berjalan murni menggunakan *Vanilla JavaScript* dan CDN library sehingga ringan dan langsung dapat di-host melalui **GitHub Pages**.

---

## 📂 Struktur Direktori

```text
├── index.html                 # Halaman utama (Minicraft 3D Sandbox & Hub)
├── gamelist.html              # Menu daftar game bergaya arcade retro
├── space_defender.html        # Game 2D Space Defender + Boss Fight
├── images/                    # Folder tangkapan layar (screenshots) untuk README
├── matching_string/           # Game tebak kata & perintah SQL
│   ├── bggame.html            # Menu utama Matching String
│   ├── selectlevel.html       # Halaman pemilihan level (Level 1 - 3)
│   ├── game3.html             # Gameplay Level 1
│   ├── gamelevel2.html        # Gameplay Level 2
│   ├── gamelevel3.html        # Gameplay Level 3
│   ├── gamepict/              # Aset gambar UI & feedback jawaban
│   └── img/                   # Aset tombol & latar belakang
├── maze_runner/               # Game 3D First-Person Maze Shooter
│   ├── index.html             # Engine utama Maze Runner 3D
│   └── level1.js - level7.js  # Konfigurasi peta & monster untuk Level 1 - 7
└── super_mario/               # Game 3D Platformer
    ├── index.html             # Engine utama Super Mario 3D
    └── level1.js - level2.js  # Konfigurasi dunia & koin untuk Level 1 - 2
