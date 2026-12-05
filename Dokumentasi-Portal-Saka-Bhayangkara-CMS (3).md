# Dokumentasi Portal Saka Bhayangkara Jatinegara (CMS Admin)

Dokumen ini dibuat dari file `saka_bhayangkara_jatinegara_portal_admin_cms.html` (versi dengan fitur **Ubah Sandi Admin**, **Edit Ikon & Logo**, **Galeri Foto**, dan **Foto Latar Hero**).

## 1. Ringkasan

Portal satu halaman (single-file HTML) untuk Satuan Karya Pramuka Bhayangkara Ranting Jatinegara. Halaman publik dan panel admin berada dalam satu file. Panel admin dibuka lewat `#admin`, tanpa backend. Semua data disimpan di browser (`localStorage`) dan dapat diekspor menjadi HTML publik.

| Aspek | Detail |
|---|---|
| Bahasa | HTML, JavaScript vanilla, Tailwind CSS (CDN) |
| Ikon / Font | Font Awesome 6.5.1, Google Fonts (Inter, Plus Jakarta Sans) |
| Penyimpanan | `localStorage` key `saka_bhayangkara_jatinegara_cms_v2` |
| Sesi admin | `sessionStorage` key `saka_bhayangkara_admin_auth` |
| Foto latar hero | Disimpan di dalam `cmsState.hero` (`bgImage` berupa data URL JPEG, `bgOverlay` angka 0 sampai 90), ikut terekspor |
| Foto galeri | Disimpan di dalam `cmsState` (`section.photos[]`, berupa data URL JPEG), ikut terekspor |
| Ikon & logo | Disimpan di dalam `cmsState` (`brand.logo` dan field `icon` tiap item), ikut tersimpan dan terekspor bersama konten |
| Sandi admin | `localStorage` key `saka_bhayangkara_admin_cred_v1` (hash, bukan teks asli) |
| Batas login | `localStorage` key `saka_bhayangkara_admin_lock_v1` |
| Akses admin | URL `#admin` + sandi (bawaan: `bhayangkara2026`, wajib diganti) |
| Ekspor | Unduh HTML publik bersih (data tertanam di `defaultCMSData`) |
| Ukuran | Sekitar 1.700 baris, sekitar 100 KB |

---

## 2. Struktur Halaman

```mermaid
flowchart TB
    subgraph Publik
        NAV[Navbar dinamis]
        HERO[Hero + 4 kartu statistik]
        MAIN[Container bagian dinamis<br/>about, krida, schedule, social, contact, announcement]
        FOOT[Footer + tautan bagian + Portal Pengurus]
    end
    subgraph "Khusus Admin (#admin + login)"
        TOP[Admin top bar: aksi cepat]
        TOOL[Toolbar per bagian: naik, turun, sembunyikan, edit, hapus]
        BOT[Admin bottom bar: Buat Bagian Baru]
    end
    subgraph Modal
        M1[Login admin]
        M2[Editor Hero & Statistik]
        M3[Tambah / Edit Bagian]
        M4[Konfirmasi hapus / reset]
    end
    TOP --> MAIN
    TOOL --> MAIN
```

| Blok | ID / Elemen | Keterangan |
|---|---|---|
| Admin top bar | `#admin-workspace-bar` | Tombol: Edit Hero & Statistik, Tambah Bagian, toggle Edit Teks Langsung, Ekspor HTML Publik, **Ikon & Logo**, **Ubah Sandi**, Reset, Keluar |
| Navbar | `#main-navbar`, `#dynamic-nav-links`, `#mobile-nav-drawer` | Menu dibuat otomatis dari bagian yang tampil (judul dipotong 22 karakter + `...`) |
| Hero | `#hero-badge`, `#hero-title`, `#hero-subtitle`, `#hero-stats-grid`, `#hero-bg-layer` | Teks hero, 4 kartu statistik, dan lapisan foto latar (tersembunyi bila tidak ada foto) |
| Konten | `#cms-sections-container` | Semua bagian dirender dari `cmsState.sections` |
| Admin bottom bar | `#admin-bottom-bar` | Tombol "+ Buat Bagian Baru" |
| Footer | `#footer-nav-links` | Tautan bagian otomatis; info markas dan teks hak cipta bersifat statis |
| Toast | `#toast-container` | Notifikasi sukses, error, atau info |

---

## 3. Model Data (ERD Logis)

Seluruh data berada dalam satu objek `cmsState`.

```mermaid
erDiagram
    CMS ||--|| BRAND : "punya 1"
    CMS ||--|| HERO : "punya 1"
    CMS ||--o{ SECTION : "punya banyak (berurutan)"
    HERO ||--|{ STAT : "4 kartu"
    SECTION ||--o{ ABOUT_CARD : "type=about"
    SECTION ||--o{ KRIDA_ITEM : "type=krida"
    SECTION ||--o{ SCHEDULE_ITEM : "type=schedule"
    SECTION ||--o{ SOCIAL_ITEM : "type=social"
    SECTION ||--o{ PHOTO : "type=gallery"

    CMS {
        object brand
        object hero
        array sections
    }
    BRAND {
        string logo "kelas Font Awesome atau gambar (data URL / link)"
    }
    HERO {
        string badge
        string title
        string subtitle
        string bgImage "opsional: foto latar (data URL JPEG, maks 1920 px)"
        number bgOverlay "opsional: kegelapan lapisan foto, 0 sampai 90 persen"
    }
    STAT {
        string value
        string label
    }
    SECTION {
        string id "mis. sec-tentang / sec-custom-timestamp"
        string type "about, krida, schedule, social, contact, announcement, gallery"
        boolean visible "false = draft"
        string badge
        string title
        string subtitle
        string address "social dan contact"
        string phone "contact"
        string email "contact"
        string date "announcement"
        string content "announcement"
        number columns "gallery: 2, 3, atau 4"
    }
    PHOTO {
        string src "data URL JPEG hasil unggah (maks 1280 px)"
        string caption "keterangan foto (boleh kosong)"
    }
    ABOUT_CARD {
        string icon "kelas Font Awesome atau gambar"
        string title
        string desc
    }
    KRIDA_ITEM {
        string code "KRIDA 01..04"
        string name
        string icon "kelas Font Awesome atau gambar"
        string description
    }
    SCHEDULE_ITEM {
        string day
        string time
        string activity
        string location
    }
    SOCIAL_ITEM {
        string platform "nama kanal"
        string handle "username atau nomor"
        string url
        string icon "kelas Font Awesome atau gambar"
        string color "gradien Tailwind"
    }
```

### 3.1 Jenis bagian (`section.type`)

| Type | Field khusus | Dapat dibuat baru? | Cara edit |
|---|---|---|---|
| `about` | `cards[]` (icon, title, desc) | Tidak (bawaan) | Modal edit atau inline |
| `krida` | `items[]` (code, name, icon, description) | Tidak (bawaan) | Modal edit atau inline |
| `schedule` | `schedules[]` (day, time, activity, location) | Ya | Modal edit atau inline |
| `social` | `socials[]`, `address` | Ya | Modal edit atau inline |
| `contact` | `phone`, `email`, `address` | Ya | Modal edit atau inline |
| `announcement` | `date`, `content` | Ya | Modal edit atau inline |
| `gallery` | `photos[]` (src, caption), `columns` | Ya | Tombol di dalam bagian + modal edit (jumlah kolom) |

### 3.2 Data bawaan (`defaultCMSData`)

| Bagian | `id` | Isi bawaan |
|---|---|---|
| Logo situs | – | `brand.logo` = `fa-solid fa-shield-halved` (perisai) |
| Hero | – | Badge "Pangkalan Polsek Jatinegara • Polres Metro Jakarta Timur"; 4 statistik: 4 Krida, Polsek, Penegak, 24/7 |
| Tentang | `sec-tentang` | 3 kartu: Visi & Misi, Struktur & Pangkalan, Bakti & Pengabdian |
| Krida | `sec-krida` | Tibmas, Lantas, PPB, TPTKP |
| Jadwal | `sec-jadwal` | Sabtu 13.00–17.00 (Latihan Rutin); Minggu tentatif 07.00–11.00 (Bakti Masyarakat) |
| Media sosial | `sec-medsos` | Instagram, WhatsApp, YouTube + alamat sanggar |
| Kontak | `sec-kontak` | Telepon, email, alamat Polsek Jatinegara |

### 3.3 Contoh JSON ringkas

```json
{
  "hero": {
    "badge": "Pangkalan Polsek Jatinegara • Polres Metro Jakarta Timur",
    "title": "…",
    "subtitle": "…",
    "stats": [ { "value": "4 Krida", "label": "Bidang Keterampilan Khusus" } ]
  },
  "sections": [
    {
      "id": "sec-medsos",
      "type": "social",
      "visible": true,
      "badge": "KANAL RESMI",
      "title": "Media Sosial & Dokumentasi",
      "subtitle": "…",
      "socials": [
        {
          "platform": "Instagram Resmi",
          "handle": "@sakabhayangkara_jatinegara",
          "url": "https://instagram.com",
          "icon": "fa-brands fa-instagram",
          "color": "from-pink-600 to-amber-600"
        }
      ],
      "address": "Sanggar Bakti Saka Bhayangkara: …"
    }
  ]
}
```

---

## 4. Alur dan Fitur

### 4.1 Routing & login admin

```mermaid
flowchart TD
    A[Buka halaman] --> B{Hash = #admin?}
    B -- Tidak --> P[Tampilan publik]
    B -- Ya --> C{Sudah login?}
    C -- Ya --> AD[Mode admin aktif]
    C -- Tidak --> L[Modal login]
    L --> K{Sedang terkunci?}
    K -- Ya --> E2[Pesan tunggu N detik]
    K -- Tidak --> V{Hash sandi cocok?}
    V -- Ya --> AD
    V -- Tidak --> E[Pesan error + hitung percobaan gagal]
    L -- Kembali ke Publik --> P
    AD -- Keluar / Lihat Publik --> P
```

- Tautan masuk: **Portal Pengurus** di footer, atau langsung ke `…/index.html#admin`.
- Mode admin aktif jika `hash == #admin` **dan** `isAdminAuthenticated == true`.
- Admin menampilkan semua bagian (termasuk draft). Publik hanya menampilkan bagian dengan `visible !== false`.

### 4.2 Fitur panel admin

| Fitur | Fungsi | Keterangan |
|---|---|---|
| Edit teks langsung | `toggleInlineEdit()`, `attachInlineListeners()` | Klik teks di halaman untuk mengedit (contenteditable); tersimpan otomatis saat kehilangan fokus (`blur`). Default: ON |
| Editor Hero & Statistik | `openHeroModal()`, `handleHeroFormSubmit()` | Badge, judul, subjudul, dan 4 kartu statistik |
| Tambah bagian | `openSectionModal()`, `handleSectionFormSubmit()` | Pilih jenis (Sosial, Jadwal, Kontak, Pengumuman) + judul, badge, subjudul, status |
| Edit bagian | `openEditSectionModal(id)` | Bagian bawaan (about, krida) hanya bisa ubah teks kartu; jenis tidak bisa diganti |
| Urutkan bagian | `moveSection(index, ±1)` | Tukar posisi dengan bagian sebelah |
| Tampil / sembunyikan | `toggleSectionVisibility(id)` | Status DRAFT atau PUBLIK; menu navigasi ikut menyesuaikan |
| Hapus bagian | `confirmDeleteSection(id)` | Memakai dialog konfirmasi |
| Ubah sandi | `openPasswordModal()`, `handlePasswordChangeSubmit()` | Lihat bagian 4.4 |
| Reset | `openResetConfirmModal()` | Mengembalikan `defaultCMSData` (konten saja, sandi tidak ikut direset) |
| Ekspor HTML publik | `exportCleanPublicHTML()` | Lihat 4.3 |

### 4.3 Alur penyimpanan & ekspor

```mermaid
flowchart LR
    D[defaultCMSData<br/>di dalam HTML] -->|boot| S[cmsState]
    LS[(localStorage<br/>saka_bhayangkara_jatinegara_cms_v2)] -->|jika valid, menimpa| S
    ADM[Edit admin / inline] --> S
    S -->|saveCMSState| LS
    S -->|renderApp| UI[Halaman]
    S -->|exportCleanPublicHTML| EX[File HTML publik baru<br/>defaultCMSData diganti isi cmsState]
```

Ekspor bekerja dengan merender tampilan publik sementara (admin dimatikan), mengambil `outerHTML`, lalu mengganti blok `const defaultCMSData = {...};` dengan state terbaru dalam format JSON. Ekspor juga mengganti `const ADMIN_CRED_DEFAULT = null;` dengan hash sandi yang aktif, supaya sandi baru berlaku di situs yang dipublikasikan. File diunduh sebagai `saka-bhayangkara-jatinegara-publik-YYYY-MM-DD.html`.

### 4.4 Manajemen sandi admin

Data sandi disimpan **terpisah** dari `cmsState` dan tidak ikut tombol Reset.

```mermaid
erDiagram
    ADMIN_CREDENTIAL {
        string algo "pbkdf2 atau fallback"
        string salt "16 byte acak (hex)"
        string hash "PBKDF2-SHA256, 150.000 iterasi"
    }
    LOGIN_LOCK {
        number count "jumlah gagal berturut-turut"
        number until "waktu buka kunci (ms epoch)"
    }
```

| Sumber sandi (urutan prioritas) | Keterangan |
|---|---|
| 1. `localStorage` `saka_bhayangkara_admin_cred_v1` | Sandi yang diubah lewat modal di browser ini |
| 2. `ADMIN_CRED_DEFAULT` di dalam HTML | Terisi otomatis saat Ekspor HTML Publik |
| 3. Sandi bawaan | `bhayangkara2026` atau `admin123`, hanya jika 1 dan 2 kosong |

```mermaid
flowchart TD
    A[Klik Ubah Sandi] --> B[Isi sandi saat ini, baru, konfirmasi]
    B --> C{Sandi saat ini benar?}
    C -- Tidak --> X[Pesan error]
    C -- Ya --> D{Sandi baru valid?<br/>min 8 karakter, beda dari lama,<br/>bukan sandi bawaan, konfirmasi cocok}
    D -- Tidak --> X
    D -- Ya --> E[Buat salt + hash, simpan ke localStorage]
    E --> F[Reset hitungan gagal login, sembunyikan petunjuk sandi bawaan]
    F --> G[Ekspor HTML Publik agar berlaku di situs publik]
```

Aturan:

- Sandi minimal 8 karakter, harus berbeda dari sandi saat ini, dan tidak boleh sama dengan sandi bawaan.
- Setelah sandi diganti, sandi lama dan `admin123` ditolak.
- Petunjuk sandi bawaan di modal login hanya tampil selama sandi belum diganti.
- Login gagal 5 kali berturut-turut mengunci login 60 detik; kunci bertahan walau halaman di-refresh.
- Selama masih memakai sandi bawaan, muncul notifikasi pengingat setelah login.
- Jika browser tidak mendukung `crypto.subtle`, dipakai hash cadangan (`fallback`) yang lebih lemah.
- **Lupa sandi:** jika belum pernah ekspor, hapus data situs di browser. Jika sudah pernah ekspor, edit file HTML dan ubah `ADMIN_CRED_DEFAULT` kembali menjadi `null`.

### 4.5 Edit ikon & logo

Ikon dan logo kini bisa diganti dari panel admin tanpa menyentuh kode.

**Cara membuka**

| Dari mana | Isi yang muncul |
|---|---|
| Tombol **Ikon & Logo** di admin top bar | Logo situs + seluruh ikon (Tentang, Krida, Media Sosial) |
| Tombol **Edit Ikon** di toolbar tiap bagian (hanya pada bagian *about*, *krida*, *social*) | Ikon pada bagian tersebut saja |

Klik **Ganti** pada baris yang diinginkan (contoh: ikon "YouTube Channel"), lalu pilih salah satu cara:

1. **Pilih dari daftar:** sekitar 50 ikon siap pakai (YouTube, Instagram, TikTok, WhatsApp, Facebook, X, Telegram, LinkedIn, Spotify, GitHub, Discord, Pinterest, Snapchat, serta ikon umum seperti perisai, lokasi, kalender, kamera, tenda).
2. **Ketik kelas Font Awesome** secara manual, misalnya `fa-brands fa-tiktok`. Hanya huruf, angka, spasi, dan tanda hubung yang diterima.
3. **Gambar atau logo sendiri:** unggah file gambar (diperkecil otomatis maks. 192 px dan disimpan sebagai PNG) atau tempel link gambar `https://...`.

Tombol **Kembalikan bawaan** memulihkan ikon awal. Klik **Terapkan** untuk menyimpan; perubahan langsung terlihat dan tersimpan di `localStorage`.

**Format nilai `icon`**

| Nilai | Dirender sebagai |
|---|---|
| `fa-brands fa-youtube` (kelas lengkap) | Ikon Font Awesome |
| `fa-users-gear` (tanpa prefix, format data lama) | Ikon Font Awesome (otomatis diberi `fa-solid`) |
| `data:image/png;base64,...` atau `https://...` | Gambar (`<img>`) di dalam wadah ikon yang sama |
| kosong | Ikon cadangan sesuai jenis item |

**Logo situs** (`brand.logo`) dipakai di tiga tempat sekaligus: navbar, kartu emblem di hero, dan footer.

Catatan:

- Menyimpan bagian *Media Sosial* lewat modal **Edit Bagian** tidak lagi mereset ikon dan warna yang sudah diganti.
- Ikon dan logo ikut terekspor lewat **Ekspor HTML Publik**.
- Gambar tersimpan sebagai Base64 di dalam data, sehingga banyak gambar besar memperbesar ukuran file. Pakai logo sederhana.
- Warna latar ikon (gradien) belum bisa diubah lewat panel.

### 4.6 Galeri foto

Jenis bagian baru **Galeri Foto** untuk dokumentasi kegiatan.

**Membuat galeri:** klik **Tambah Bagian**, pilih **Galeri Foto**, isi judul/badge, pilih jumlah kolom (2, 3, atau 4), lalu simpan.

**Menambah foto:** di dalam bagian galeri (mode admin) klik **Tambah Foto**, lalu pilih satu atau banyak foto sekaligus.

| Aksi (mode admin) | Cara |
|---|---|
| Tambah foto | Tombol **Tambah Foto** (bisa pilih banyak file) |
| Ubah keterangan | Klik tulisan di bawah foto (butuh **Edit Teks Langsung** aktif) |
| Geser urutan | Tombol panah kiri/kanan di pojok foto |
| Hapus foto | Tombol tempat sampah di pojok foto (ada konfirmasi) |
| Ubah jumlah kolom | **Edit Bagian**; foto yang sudah ada tidak hilang |
| Sembunyikan galeri | **Sembunyikan** di toolbar bagian (jadi draft) |

**Tampilan pengunjung:** grid foto berkartu (2 kolom di ponsel, 2 sampai 4 kolom di layar lebar). Klik foto membuka penampil layar penuh dengan keterangan, tombol sebelumnya/berikutnya, tombol panah keyboard, geser jari di ponsel, dan **Esc** untuk menutup.

**Pemrosesan foto**

- Foto diperkecil otomatis ke maksimal 1280 px pada sisi terpanjang dan disimpan sebagai JPEG kualitas 80 (sekitar 100 sampai 250 KB per foto).
- File yang bukan gambar atau lebih dari 20 MB dilewati, dan jumlahnya dilaporkan lewat notifikasi.
- Sebelum disimpan, ukuran data dicek terhadap batas penyimpanan browser (sekitar 5 MB). Jika tidak muat, penambahan dibatalkan dan foto lama tetap aman.
- Foto ikut terekspor lewat **Ekspor HTML Publik**.

### 4.7 Foto latar hero

Hero (banner paling atas) kini bisa diberi foto latar.

**Cara memasang:** klik **Edit Hero & Statistik** di admin top bar, lalu di bagian **Foto Latar Hero (Background)**:

1. Pilih file foto. Pratinjau langsung tampil.
2. Atur slider **Kegelapan lapisan foto** (0 sampai 90 persen, bawaan 65) agar tulisan putih tetap terbaca.
3. Klik **Simpan Perubahan Hero**.

**Cara mengganti atau menghapus:** buka lagi modal yang sama, pilih foto baru, atau klik **Hapus foto latar**, lalu simpan. Klik **Batal** akan membuang semua perubahan foto yang belum disimpan.

| Aspek | Perilaku |
|---|---|
| Tanpa foto | Tampilan hero sama persis seperti sebelumnya (diuji piksel demi piksel) |
| Dengan foto | Foto menutupi seluruh hero (cover, rata tengah) di bawah lapisan gelap dan di belakang teks |
| Ukuran foto | Diperkecil otomatis ke maksimal 1920 px, JPEG kualitas 80 (sekitar 100 sampai 400 KB) |
| Penyimpanan | `hero.bgImage` dan `hero.bgOverlay`; ikut terekspor lewat **Ekspor HTML Publik** |
| Penyimpanan penuh | Jika tidak muat di penyimpanan browser, foto tidak disimpan dan teks hero tetap tersimpan |
| File bukan gambar | Ditolak dengan pesan error |

Catatan: foto yang sangat besar memperbesar file HTML hasil ekspor, karena foto tersimpan sebagai teks Base64. Pilih foto yang tidak terlalu detail.

---

## 5. Referensi Fungsi JavaScript

| Kelompok | Fungsi | Peran |
|---|---|---|
| State | `loadCMSState()`, `saveCMSState(notify)` | Baca dan tulis `localStorage`; validasi `hero` dan `sections` |
| Auth & routing | `isAdminRoute()`, `isInActiveAdminMode()`, `handleHashRouting()`, `navigateToAdmin()`, `handleAdminLogin()`, `cancelAdminLogin()`, `exitAdminMode()` | Gerbang `#admin` |
| Render | `renderApp()`, `renderSectionTemplate()`, `renderNavigation()`, `toggleMobileMenu()` | Menggambar ulang seluruh halaman dari state |
| Inline edit | `toggleInlineEdit()`, `attachInlineListeners()` | Menyimpan hasil edit teks langsung ke state lewat atribut `data-*` |
| Hero | `openHeroModal()`, `closeHeroModal()`, `handleHeroFormSubmit()` | Edit hero dan statistik |
| Bagian | `moveSection()`, `toggleSectionVisibility()`, `confirmDeleteSection()`, `openSectionModal()`, `openEditSectionModal()`, `closeSectionModal()`, `renderBuiltInStructuredFields()`, `renderTemplateFormFields()`, `handleSectionFormSubmit()` | CRUD bagian |
| Konfirmasi | `openResetConfirmModal()`, `closeConfirmModal()` | Dialog umum |
| Ekspor | `exportCleanPublicHTML()` | Unduh HTML publik (termasuk hash sandi) |
| Foto latar hero | `applyHeroBackground()`, `initHeroBgControls()`, `onHeroBgFile()`, `fileToHeroBgDataURL()`, `removeHeroBg()`, `onHeroOverlayInput()`, `commitHeroBackground()` | Menampilkan foto latar dan mengelola kontrol di modal hero |
| Galeri | `renderGalleryTemplate()`, `openGalleryUpload()`, `handleGalleryFiles()`, `fileToGalleryDataURL()`, `moveGalleryPhoto()`, `confirmDeleteGalleryPhoto()`, `openLightbox()`, `showLightbox()`, `stepLightbox()`, `closeLightbox()` | Render galeri, unggah dan perkecil foto, urutan, hapus, penampil layar penuh |
| Ikon & logo | `renderIcon()`, `isImageIcon()`, `applyBrandLogo()`, `openIconManager()`, `closeIconManager()`, `renderIconManager()`, `openIconPicker()`, `closeIconPicker()`, `pickPresetIcon()`, `onIconManualInput()`, `onIconUrlApply()`, `onIconFileChange()`, `fileToIconDataURL()`, `resetIconToDefault()`, `applyIconPicker()` | Pengelola dan pemilih ikon, render ikon (Font Awesome atau gambar) |
| Sandi | `hashPassword()`, `createCredential()`, `getActiveCredential()`, `verifyPasscode()`, `openPasswordModal()`, `closePasswordModal()`, `togglePasswordVisibility()`, `handlePasswordChangeSubmit()` | Hash, verifikasi, dan ubah sandi |
| Batas login | `getLockState()`, `getLoginLockSeconds()`, `registerLoginFailure()`, `resetLoginFailures()`, `updateLoginHints()` | Penguncian setelah 5 kali gagal dan tampilan petunjuk login |
| Util | `showToast()`, `escapeHTML()` | Notifikasi dan pencegahan XSS pada teks |

Atribut `data-*` yang dipakai inline edit:

| Atribut | Arti |
|---|---|
| `data-hero-field` | Field hero (`badge`, `title`, `subtitle`) |
| `data-hero-stat` + `data-stat-field` | Indeks statistik + `value` atau `label` |
| `data-sec-id` + `data-field` | Bagian + field di tingkat bagian |
| `data-array` + `data-idx` | Nama array (`cards`, `items`, `schedules`, `socials`, `photos`) + indeks elemen |

---

## 6. Catatan Teknis & Keterbatasan

1. **Pengaman sandi hanya di sisi klien.** Sandi disimpan sebagai hash, tetapi hash ikut terlihat di source file yang dipublikasikan, dan halaman login masih bisa dilewati lewat console browser oleh orang yang paham teknis. Ini penghalang ringan, bukan keamanan sungguhan; gunakan sandi yang panjang dan unik. Sandi bawaan `bhayangkara2026` dan `admin123` tertulis di source, jadi wajib diganti.
2. **Template media sosial bersifat tetap.** Form tambah/edit bagian *social* hanya menyediakan 3 kanal (Instagram, WhatsApp, YouTube). Ikon bisa diganti lewat fitur Edit Ikon (lihat 4.5), tetapi tidak ada tombol tambah/hapus kanal lewat modal. Menyimpan bagian ini lewat modal mempertahankan ikon dan warna, namun mengembalikan nama platform ke default.
3. **Template jadwal terbatas 2 baris.** Form jadwal hanya memuat 2 entri; baris yang kegiatannya kosong diabaikan.
4. **Footer sebagian statis.** Teks deskripsi, alamat markas, "Latihan Rutin: Setiap Sabtu", dan hak cipta tidak ikut data CMS.
5. **Gambar terbatas pada ikon dan logo.** Logo situs dan ikon bisa memakai gambar sendiri, tetapi model data belum memiliki foto pengurus atau galeri.
6. **Batas jumlah foto.** Penyimpanan browser (`localStorage`) sekitar 5 MB, atau kira-kira 20 sampai 40 foto. Ukuran file HTML hasil ekspor juga ikut membesar. Untuk galeri yang sangat besar, pertimbangkan hosting gambar terpisah.
7. **Data per-browser.** Perubahan tersimpan di `localStorage` perangkat yang dipakai. Agar permanen untuk semua pengunjung, hasil ekspor harus diunggah ulang (misalnya ke GitHub Pages).
8. **Ketergantungan CDN.** Tailwind, Font Awesome, dan Google Fonts dimuat dari internet; tanpa koneksi tampilan akan rusak.
9. **Nama menu dipotong.** Menu desktop memotong judul bagian lebih dari 24 karakter.

## 7. Cara Pakai Singkat

1. Buka `index.html#admin` dan masukkan sandi. Pertama kali: ganti sandi bawaan lewat tombol **Ubah Sandi**.
2. Ubah teks langsung di halaman, atau pakai **Edit Hero & Statistik** dan **Edit Bagian**. Pasang foto latar hero lewat **Edit Hero & Statistik**. Ganti logo dan ikon lewat **Ikon & Logo** (atau **Edit Ikon** di toolbar bagian).
3. Untuk dokumentasi kegiatan, buat bagian **Galeri Foto** lalu klik **Tambah Foto**. Tambah bagian lain lewat **Tambah Bagian**, atur urutan dengan tombol panah, dan gunakan **Sembunyikan** untuk draft.
4. Klik **Ekspor HTML Publik**, lalu unggah file hasil unduhan ke hosting. Ekspor juga wajib diulang setelah mengganti sandi.
