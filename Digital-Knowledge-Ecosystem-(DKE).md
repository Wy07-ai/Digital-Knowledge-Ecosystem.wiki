<p>Platform web terpadu untuk pembelajar mandiri: <strong>6 modul independen</strong> dengan <strong>satu database SQLite</strong> dan <strong>satu sistem login</strong>. Dibuat sebagai Tugas Besar <strong>Interaksi Manusia dan Komputer (IMK)</strong>, Teknik Informatika, Universitas Bale Bandung.</p>
<p><strong>Stack:</strong> Python 3.10+ · Flask (Blueprint) · sqlite3 · Jinja2 · HTML5 · Tailwind CSS (CDN) · JavaScript biasa</p>
<h2>Modul</h2>

Modul | URL | Aksen | Fungsi
-- | -- | -- | --
Information System | /infosys/ | Indigo #4F46E5 | Profil, log aktivitas, statistik lintas modul, keamanan
E-Commerce | /ecommerce/ | Amber #F59E0B | Katalog, keranjang, checkout simulasi, pesanan
E-Learning | /elearning/ | Biru #2563EB | Kelas, materi, progres, kuis
E-Tutorial | /etutorial/ | Violet #7C3AED | Tutorial bernomor dengan snippet kode
Portal | /portal/ | Rose #E11D48 | Artikel pilihan per kategori
Forum | /forum/ | Teal #0D9488 | Thread, balasan bersarang, tandai solusi


<h2>Batasan masalah</h2>
<ol>
<li><strong>Platform:</strong> aplikasi web responsif; tidak ada aplikasi native.</li>
<li><strong>Skala:</strong> tiap modul berskala MVP, fungsional, interaktif, punya lebih dari satu form.</li>
<li><strong>E-Commerce:</strong> checkout simulasi (tanpa payment gateway, pengiriman, pembayaran nyata).</li>
<li><strong>Konten:</strong> seed data terbatas (6 produk, 3 kursus, 5 tutorial, 10 artikel, 5 thread).</li>
<li><strong>Video:</strong> tautan/embed atau berkas lokal ringan; tanpa unggah video oleh pengguna.</li>
<li><strong>Autentikasi:</strong> email + kata sandi dengan sesi; tanpa OAuth dan verifikasi email.</li>
<li><strong>Forum:</strong> moderasi minimal; tanpa chat real-time; notifikasi hanya in-app.</li>
<li><strong>Database:</strong> SQLite satu berkas; bukan untuk beban tinggi.</li>
<li><strong>Bahasa antarmuka:</strong> Indonesia.</li>
<li><strong>Pengujian:</strong> Chrome, Edge, Firefox di desktop dan Android; aksesibilitas dasar, bukan sertifikasi WCAG penuh.</li>
<li><strong>Pengembang:</strong> satu orang, selesai sebelum hari UAS.</li>
</ol>
<h2>Hal yang perlu dikonfirmasi ke dosen</h2>
<ol>
<li>Pengerjaan <strong>individu</strong> diperbolehkan (PPT menyebut kelompok maksimal 3 orang).</li>
<li><strong>Python/Flask</strong> diterima (PPT mencantumkan PHP, ASP, .NET, Java, HTML5).</li>
<li>Pendekatan analisis: struktural (DFD), UML, atau keduanya.</li>
<li>Tanggal UAS dan format pengumpulan.</li>
<li>User profile masih asumsi; validasi dengan 5-8 calon pengguna.</li>
</ol>
<p>########## AKHIR: Roadmap-dan-Pengumpulan ##########</p>
<p>########## HALAMAN: _Sidebar ##########</p>
<p><strong><a href="https://claude.ai/chat/Home">DKE Wiki</a></strong></p>
<p><strong>Mulai</strong></p>
<ul>
<li><a href="https://claude.ai/chat/Instalasi-dan-Menjalankan">Instalasi dan Menjalankan</a></li>
<li><a href="https://claude.ai/chat/Arsitektur-Sistem">Arsitektur Sistem</a></li>
<li><a href="https://claude.ai/chat/Database">Database</a></li>
</ul>
<p><strong>Modul</strong></p>
<ul>
<li><a href="https://claude.ai/chat/Modul-Information-System">Information System</a></li>
<li><a href="https://claude.ai/chat/Modul-E-Commerce">E-Commerce</a></li>
<li><a href="https://claude.ai/chat/Modul-E-Learning">E-Learning</a></li>
<li><a href="https://claude.ai/chat/Modul-E-Tutorial">E-Tutorial</a></li>
<li><a href="https://claude.ai/chat/Modul-Portal">Portal</a></li>
<li><a href="https://claude.ai/chat/Modul-Forum">Forum</a></li>
</ul>
<p><strong>Analisis dan Desain</strong></p>
<ul>
<li><a href="https://claude.ai/chat/Analisis-Pengguna">Analisis Pengguna</a></li>
<li><a href="https://claude.ai/chat/Spesifikasi-Fungsional">Spesifikasi Fungsional</a></li>
<li><a href="https://claude.ai/chat/Perancangan-Antarmuka">Perancangan Antarmuka</a></li>
</ul>
<p><strong>Proyek</strong></p>
<ul>
<li><a href="https://claude.ai/chat/Keamanan-dan-Pengujian">Keamanan dan Pengujian</a></li>
<li><a href="https://claude.ai/chat/Roadmap-dan-Pengumpulan">Roadmap dan Pengumpulan</a></li>
</ul>
<p>########## AKHIR: _Sidebar ##########</p>
<p>########## HALAMAN: _Footer ##########</p>
<p>Digital Knowledge Ecosystem · Tugas Besar IMK · Teknik Informatika, Universitas Bale Bandung</p>
<p>########## AKHIR: _Footer ##########</p></body></html><!--EndFragment-->
</body>
</html>PANDUAN: Setiap bagian di bawah = 1 halaman wiki. Judul halaman = nama setelah 'HALAMAN:' (spasi atau tanda hubung sama saja).
Salin isi di antara dua penanda, tempel ke halaman wiki yang sesuai di GitHub.

########## HALAMAN: Home ##########

# Digital Knowledge Ecosystem (DKE)

Platform web terpadu untuk pembelajar mandiri: **6 modul independen** dengan **satu database SQLite** dan **satu sistem login**. Dibuat sebagai Tugas Besar **Interaksi Manusia dan Komputer (IMK)**, Teknik Informatika, Universitas Bale Bandung.

**Stack:** Python 3.10+ · Flask (Blueprint) · sqlite3 · Jinja2 · HTML5 · Tailwind CSS (CDN) · JavaScript biasa

## Modul

| Modul | URL | Aksen | Fungsi |
|---|---|---|---|
| [[Information System](https://claude.ai/chat/Modul-Information-System)](Modul-Information-System) | `/infosys/` | Indigo `#4F46E5` | Profil, log aktivitas, statistik lintas modul, keamanan |
| [[E-Commerce](https://claude.ai/chat/Modul-E-Commerce)](Modul-E-Commerce) | `/ecommerce/` | Amber `#F59E0B` | Katalog, keranjang, checkout simulasi, pesanan |
| [[E-Learning](https://claude.ai/chat/Modul-E-Learning)](Modul-E-Learning) | `/elearning/` | Biru `#2563EB` | Kelas, materi, progres, kuis |
| [[E-Tutorial](https://claude.ai/chat/Modul-E-Tutorial)](Modul-E-Tutorial) | `/etutorial/` | Violet `#7C3AED` | Tutorial bernomor dengan snippet kode |
| [[Portal](https://claude.ai/chat/Modul-Portal)](Modul-Portal) | `/portal/` | Rose `#E11D48` | Artikel pilihan per kategori |
| [[Forum](https://claude.ai/chat/Modul-Forum)](Modul-Forum) | `/forum/` | Teal `#0D9488` | Thread, balasan bersarang, tandai solusi |

## Nilai utama (sudut pandang IMK)

- **Konsistensi lintas modul**: komponen, warna, dan perilaku sama, tetapi tiap modul punya layout khas.
- **Anti-disorientasi**: [[navigasi 3 level](https://claude.ai/chat/Perancangan-Antarmuka#navigasi-3-level)](Perancangan-Antarmuka#navigasi-3-level) (Kembali, breadcrumb, App Switcher/Home).
- **Adaptif**: Light/Dark Mode, Desktop/Mobile View, ukuran font bacaan, pengaturan hierarkis (global dan per modul).
- **Umpan balik jelas**: micro-interactions 150-300 ms dan toast sebagai pengganti `alert()`.

## Peta wiki

| Halaman | Isi |
|---|---|
| [[Instalasi dan Menjalankan](https://claude.ai/chat/Instalasi-dan-Menjalankan)](Instalasi-dan-Menjalankan) | Cara memasang, seed data, akun demo |
| [[Arsitektur Sistem](https://claude.ai/chat/Arsitektur-Sistem)](Arsitektur-Sistem) | Struktur folder, Blueprint, cara kerja inti |
| [[Database](https://claude.ai/chat/Database)](Database) | 23 tabel, relasi, alur data lintas modul |
| [[Analisis Pengguna](https://claude.ai/chat/Analisis-Pengguna)](Analisis-Pengguna) | User profile dan persona |
| [[Spesifikasi Fungsional](https://claude.ai/chat/Spesifikasi-Fungsional)](Spesifikasi-Fungsional) | Aktor, use case, skenario, DFD |
| [[Perancangan Antarmuka](https://claude.ai/chat/Perancangan-Antarmuka)](Perancangan-Antarmuka) | Menu, navigasi, jaringan semantik, design token, pesan |
| [[Keamanan dan Pengujian](https://claude.ai/chat/Keamanan-dan-Pengujian)](Keamanan-dan-Pengujian) | Praktik keamanan, tes otomatis, uji manual |
| [[Roadmap dan Pengumpulan](https://claude.ai/chat/Roadmap-dan-Pengumpulan)](Roadmap-dan-Pengumpulan) | Jadwal, Definition of Done, skrip demo, risiko |

> Nama brand platform masih dapat diganti; di seluruh wiki disingkat **DKE**.

########## AKHIR: Home ##########

########## HALAMAN: Instalasi-dan-Menjalankan ##########

# Instalasi dan Menjalankan

## Prasyarat

- Python 3.10 atau lebih baru
- Koneksi internet saat demo (Tailwind dan font Inter dimuat dari CDN; tanpa internet tampilan jatuh ke `system-ui` tanpa gaya Tailwind)

Dependensi Python hanya dua: `Flask>=3.0,<4.0` dan `Werkzeug>=3.0,<4.0`.

## Langkah

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python seed.py                   # membuat instance/dke.db, 23 tabel, data contoh, akun demo
python run.py
```

Buka http://127.0.0.1:5000

## Variabel lingkungan (opsional)

| Variabel | Fungsi | Bawaan |
|---|---|---|
| `DKE_SECRET_KEY` | Kunci sesi Flask. **Wajib diganti** di luar pengembangan | `dev-only-ganti-di-produksi` |
| `FLASK_DEBUG` | `0` untuk mematikan mode debug | `1` |
| `HOST`, `PORT` | Alamat dan port | `127.0.0.1`, `5000` |
| `DKE_UI_TEST` | `0` mematikan halaman uji komponen `/dev/ui-test` | `1` |
| `DKE_DEMO_PASSWORD` | Kata sandi akun demo (sebelum seed pertama) | `Demo12345` |
| `DKE_ADMIN_PASSWORD` | Kata sandi akun admin (sebelum seed pertama) | `Admin12345!` |

## Seed data

```bash
python seed.py            # aman dijalankan ulang: tidak menggandakan data, tidak menimpa kata sandi
python seed.py --reset    # hapus semua tabel lalu bangun ulang dari nol (data lama hilang)
python seed.py --db jalur.db   # pakai berkas database lain
```

Isi seed:

- Kategori per modul
- 6 produk (2 bertipe kursus, terhubung ke kursus lewat `course_id`)
- 3 kursus (15 pelajaran, 3 kuis, 15 soal; 1 kursus gratis)
- 5 tutorial (22 langkah dengan snippet kode)
- 10 artikel (2 featured)
- 5 thread dengan 20 balasan (thread 3 sengaja berantai 4 tingkat untuk demo batas tampilan)
- Data contoh untuk akun demo

Seed berjalan dalam **satu transaksi** (gagal = `ROLLBACK`), memakai jangkar waktu tetap agar deterministik, dan ditutup dengan pemeriksaan kewajaran data.

## Akun demo

| Akun | Email | Kata sandi bawaan |
|---|---|---|
| Demo | `demo@dke.test` | `Demo12345` |
| Admin | `admin@dke.test` | `Admin12345!` |

> Ganti kata sandi bawaan bila aplikasi diakses di luar komputer sendiri. Akun budi/citra/dewi/eko@dke.test hanya pelengkap konten forum dan tidak bisa dipakai login.

## Menjalankan tes

```bash
python -m unittest discover -s tests -v
```

Lihat [[Keamanan dan Pengujian](https://claude.ai/chat/Keamanan-dan-Pengujian)](Keamanan-dan-Pengujian).

########## AKHIR: Instalasi-dan-Menjalankan ##########

########## HALAMAN: Arsitektur-Sistem ##########

# Arsitektur Sistem

## Prinsip

**Satu Blueprint = satu modul = satu folder template = satu `layout_<modul>.html`** yang mewarisi `base.html`. Tiap modul bebas punya tata letak sendiri, sementara Top-Bar dan toast tetap berasal dari `base.html`.

Integrasi lintas modul terjadi di **level data** (misalnya checkout produk kursus otomatis membuat `enrollments`), bukan di level kode antarmodul.

## Struktur folder

```
dke/
├── run.py                  # titik masuk
├── requirements.txt
├── schema.sql              # 23 tabel
├── seed.py                 # buat tabel + data contoh + akun demo
├── instance/               # dke.db dibuat di sini (tidak masuk Git)
├── docs/                   # panduan uji manual
├── tests/                  # tes otomatis (unittest)
└── app/
    ├── __init__.py         # create_app, MODULES, registrasi blueprint, hook, context processor
    ├── db.py               # get_db, close_db, init_app
    ├── utils.py            # login_required, log_activity, notify, slugify, CSRF
    ├── navigation.py       # hierarki halaman untuk Kembali + breadcrumb
    ├── module_settings.py  # get_setting / set_setting (pengaturan per modul)
    ├── main/               # Beranda, launcher, API pengaturan global
    ├── infosys/ ecommerce/ elearning/ etutorial/ portal/ forum/
    │   ├── __init__.py     # Blueprint
    │   └── routes.py       # rute modul
    ├── templates/
    │   ├── base.html       # Tailwind CDN, tema anti-kedip, Top-Bar sticky, toast-root
    │   ├── _components/    # topbar, app_switcher, breadcrumb, module_card, empty_state, _icons
    │   ├── main/
    │   └── <modul>/        # layout_<modul>.html + halaman modul
    └── static/
        ├── css/custom.css  # token Light/Dark, keyframes, Mobile View, reduced-motion
        └── js/             # theme, toast, switcher, app, cart, quiz, copy, forum, ...
```

## Blueprint dan URL

| Blueprint | Prefix | Aksen |
|---|---|---|
| `main` | `/` | - |
| `infosys` | `/infosys` | `#4F46E5` |
| `ecommerce` | `/ecommerce` | `#F59E0B` |
| `elearning` | `/elearning` | `#2563EB` |
| `etutorial` | `/etutorial` | `#7C3AED` |
| `portal` | `/portal` | `#E11D48` |
| `forum` | `/forum` | `#0D9488` |

Daftar `MODULES` di `app/__init__.py` memuat `key`, `name`, `prefix`, `accent`, dan `desc`; `key` sama dengan nama paket Python dan nama Blueprint.

## Cara kerja inti

- **`before_request`** mengisi `g.user` (dari `session["user_id"]`) dan `g.settings` (dari tabel `user_settings`, atau nilai bawaan untuk Guest).
- **`after_request`** menyimpan `last_module` dan `last_path` Member untuk tombol "Lanjutkan" dan Smart Landing. Hanya halaman HTML modul (GET, status 200); login/register/logout dilewati.
- **`login_required`** mengarahkan Guest ke `/infosys/login?next=<halaman asal>`; `is_safe_next()` mencegah open redirect.
- **`context_processor`** menyediakan `MODULES`, `current_module`, `accent`, `current_user`, dan `settings` ke semua template.

## Tema dan tampilan

- **Tema** Light/Dark/Sistem dan **tampilan** Desktop/Mobile: Guest disimpan di `localStorage` (`dke-theme`, `dke-view`); Member lewat `POST /api/settings/global` ke tabel `user_settings`.
- Skrip anti-kedip di `<head>` `base.html` menerapkan kelas `dark` dan `data-view` sebelum halaman dirender.
- **Mobile View paksa** (untuk demo di desktop) memakai aturan CSS `html[data-view='mobile']` di `custom.css`. Beri kelas `launcher-grid` / `product-grid` / `card-grid` pada grid, `stack-mobile` pada tumpukan flex, `dke-hide-mobile` pada elemen yang disembunyikan di mobile.
- **Token warna Tailwind** (`bg-page bg-surface text-ink text-muted border-line bg-primary text-on-primary bg-header text-success`) didefinisikan di `custom.css`, sehingga satu kelas berlaku untuk Light dan Dark.
- **Toast** menggantikan `alert()`: `toast(pesan, 'success|error|info|warning', ms)`. Pesan `flash()` Flask otomatis menjadi toast.
- **Halaman uji komponen:** `/dev/ui-test` (matikan di produksi dengan `DKE_UI_TEST=0`).

## Pengaturan per modul

Semua modul memakai satu pola di `app/module_settings.py`:

```python
from ..module_settings import get_setting, set_setting

speed = get_setting(user_id, "elearning", "playback_speed", default="1")
set_setting(user_id, "elearning", "playback_speed", "1.5")
```

- Disimpan di tabel `module_settings` (key-value, `UNIQUE(user_id, module_key, setting_key)`).
- `set_setting(..., None)` menghapus baris (kembali ke nilai bawaan).
- `commit=False` dipakai bila dipanggil di dalam transaksi yang lebih besar.
- Modul **tidak boleh** menulis SQL `module_settings` sendiri (dijaga oleh tes).

## Navigasi otomatis

Breadcrumb dan tombol Kembali tampil otomatis lewat `{% block page_nav %}` di `base.html` untuk setiap halaman yang terdaftar di `app/navigation.py`:

```python
node("elearning.course_detail", _course_title, parent="elearning.index")
node("elearning.lesson", _lesson_title, parent="elearning.course_detail")
```

Setiap halaman GET modul wajib punya node (dijaga `NavigationCoverageTest`).

## Beranda dan Smart Landing

- Beranda (`/`, `app/main/routes.py` + `launcher.py`): grid 6 kartu (3 kolom desktop, 2 tablet, 1 mobile) dengan widget ringkas per modul. Kegagalan satu widget tidak merusak halaman.
- Tombol **Lanjutkan** dibangun dari `user_settings.last_module` dan `last_path`; jalurnya divalidasi ulang tiap tampil.
- `landing_mode = last_module` mengalihkan ke halaman terakhir **hanya pada kedatangan pertama di sesi** (penanda `dke_landed`), supaya tombol DKE di Top-Bar tetap membuka Beranda.

## Notifikasi

Lonceng di Top-Bar menampilkan jumlah belum dibaca (`9+` bila lebih). Endpoint: `POST /api/notifications/read` (`{"id": N}` atau `{"all": true}`), klien `static/js/notif.js`.

########## AKHIR: Arsitektur-Sistem ##########

########## HALAMAN: Database ##########

# Database

Satu berkas SQLite (`instance/dke.db`) dipakai keenam modul. Skema lengkap ada di `schema.sql` (23 tabel) dan dapat dijalankan sendiri di SQLite.

## Prinsip perancangan

1. **Satu berkas SQLite**, jadi instalasi cukup menyalin satu berkas.
2. **Satu tabel `users`** untuk autentikasi terpusat; semua tabel modul merujuk ke `users.id` lewat foreign key.
3. **Tabel `categories` bersama** dengan kolom `module_key`, sehingga kategori produk, kursus, tutorial, artikel, dan forum tidak perlu tabel terpisah.
4. **`module_settings` berformat key-value** agar tiap modul punya pengaturan sendiri tanpa mengubah skema.
5. **Integrasi lintas modul di level data** (pesanan produk kursus otomatis membuat `enrollments`).
6. Harga disimpan sebagai **integer Rupiah**; waktu sebagai **teks ISO-8601** (UTC, ditampilkan WIB).

## Daftar tabel (23)

| Kelompok | Tabel |
|---|---|
| Inti / Information System | `users`, `user_settings`, `module_settings`, `activity_logs`, `notifications`, `categories` |
| E-Commerce | `products`, `cart_items`, `orders`, `order_items` |
| E-Learning | `courses`, `lessons`, `enrollments`, `lesson_progress`, `quizzes`, `quiz_questions`, `quiz_attempts` |
| E-Tutorial | `tutorials`, `tutorial_steps`, `tutorial_bookmarks` |
| Portal | `articles` (preferensi kategori disimpan di `module_settings`) |
| Forum | `threads`, `posts` |

## Kolom penting

| Tabel | Kolom kunci | Catatan |
|---|---|---|
| `users` | `email` UNIQUE, `password_hash`, `role` (`member`\|`admin`) | Kata sandi di-hash dengan `werkzeug.security` |
| `user_settings` | `theme`, `view_mode`, `landing_mode`, `last_module`, `last_path` | Pengaturan **global**, 1 baris per user |
| `module_settings` | `module_key`, `setting_key`, `setting_value` | `UNIQUE(user_id, module_key, setting_key)` |
| `orders` | `order_code` (mis. `DKE-20261112-0001`), `status`, `payment_method` | Pembayaran simulasi |
| `enrollments` | `source` (`free`\|`order`), `order_id`, `completed_at` | `UNIQUE(user_id, course_id)` |
| `quiz_attempts` | `score`, `passed`, `answers_json` | Skor dihitung di server |
| `posts` | `parent_post_id` | Balasan bersarang |
| `threads` | `is_solved`, `accepted_post_id` | Tanpa FK ke `posts` agar tidak sirkular |

> Urutan pembuatan: `products.course_id` merujuk ke `courses`, jadi buat `courses` lebih dulu (atau jalankan skema dengan `PRAGMA foreign_keys = OFF` lalu aktifkan kembali).

## Relasi

| Entitas A | Kardinalitas | Entitas B | Keterangan |
|---|---|---|---|
| users | 1 : 1 | user_settings | Pengaturan global |
| users | 1 : N | module_settings, activity_logs, notifications | |
| categories | 1 : N | products, courses, tutorials, articles, threads | Dibedakan oleh `module_key` |
| users | 1 : N | cart_items, orders | |
| orders | 1 : N | order_items | |
| products | 1 : N | cart_items, order_items | |
| courses | 1 : N | products | Produk kursus menunjuk ke kursus (opsional) |
| courses | 1 : N | lessons, quizzes | |
| quizzes | 1 : N | quiz_questions, quiz_attempts | |
| users ↔ courses | M : N | via `enrollments` | |
| users ↔ lessons | M : N | via `lesson_progress` | |
| tutorials | 1 : N | tutorial_steps | |
| users ↔ tutorials | M : N | via `tutorial_bookmarks` | |
| threads | 1 : N | posts | |
| posts | 1 : N | posts | `parent_post_id` |

## Diagram ERD (ringkas)

```mermaid
erDiagram
    users ||--|| user_settings : has
    users ||--o{ module_settings : has
    users ||--o{ activity_logs : logs
    users ||--o{ notifications : receives
    users ||--o{ cart_items : has
    users ||--o{ orders : places
    orders ||--o{ order_items : contains
    products ||--o{ cart_items : in
    products ||--o{ order_items : in
    courses ||--o{ products : "sold as"
    courses ||--o{ lessons : has
    courses ||--o{ quizzes : has
    quizzes ||--o{ quiz_questions : has
    quizzes ||--o{ quiz_attempts : has
    users ||--o{ enrollments : joins
    courses ||--o{ enrollments : has
    users ||--o{ lesson_progress : tracks
    lessons ||--o{ lesson_progress : tracked
    tutorials ||--o{ tutorial_steps : has
    users ||--o{ tutorial_bookmarks : saves
    tutorials ||--o{ tutorial_bookmarks : saved
    users ||--o{ articles : writes
    users ||--o{ threads : opens
    threads ||--o{ posts : has
    users ||--o{ posts : writes
    categories ||--o{ products : groups
    categories ||--o{ courses : groups
    categories ||--o{ tutorials : groups
    categories ||--o{ articles : groups
    categories ||--o{ threads : groups
```

## Alur data lintas modul

| Peristiwa | Tabel terlibat | Hasil bagi pengguna |
|---|---|---|
| Checkout produk bertipe kursus | `orders`, `order_items`, `enrollments`, `notifications`, `activity_logs` | Kursus muncul di E-Learning tanpa langkah tambahan |
| Pengguna membuka modul | `user_settings.last_module`, `last_path`, `activity_logs` | Smart Landing dan statistik di Information System |
| Seseorang membalas thread | `posts`, `notifications` | Penulis thread mendapat notifikasi (bila diaktifkan) |
| Kuis lulus | `quiz_attempts`, `enrollments.completed_at`, `lesson_progress` | Kursus selesai, progres 100% |
| Ganti tema / mode tampilan | `user_settings` | Tersimpan lintas perangkat dan sesi |

## Contoh: skema `users` dan `user_settings`

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  full_name TEXT NOT NULL,
  email TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  role TEXT NOT NULL DEFAULT 'member',      -- member | admin
  avatar_url TEXT, bio TEXT,
  is_active INTEGER NOT NULL DEFAULT 1,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  last_login_at TEXT
);

CREATE TABLE user_settings (
  user_id INTEGER PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  theme TEXT NOT NULL DEFAULT 'light',          -- light | dark | system
  view_mode TEXT NOT NULL DEFAULT 'desktop',    -- desktop | mobile
  landing_mode TEXT NOT NULL DEFAULT 'launcher',-- launcher | last_module
  last_module TEXT, last_path TEXT,
  updated_at TEXT
);
```

Skema lengkap seluruh 23 tabel: lihat `schema.sql` di repositori.

########## AKHIR: Database ##########

########## HALAMAN: Modul-Information-System ##########

# Modul Information System

**URL:** `/infosys/` · **Aksen:** Indigo `#4F46E5` · **Layout:** control panel, sidebar tab di kiri dan panel di kanan (di layar sempit dan Mobile View menjadi tab horizontal yang bisa digeser).

Modul ini juga memegang **autentikasi terpusat** untuk seluruh platform.

## Autentikasi (UC-IS-01..03)

| URL | Metode | Fungsi |
|---|---|---|
| `/infosys/register` | GET, POST | Registrasi: membuat `users` + `user_settings` + log `register` dalam satu transaksi |
| `/infosys/login` | GET, POST | Login; mendukung `?next=<halaman asal>`; mencatat `activity_logs` dan `last_login_at` |
| `/infosys/logout` | POST | Logout (GET hanya mengarahkan ke Beranda) |

- Kata sandi memakai `generate_password_hash`; kredensial salah memberi **pesan sama** untuk email tak dikenal dan kata sandi salah.
- `next` hanya diterima bila jalur lokal (menolak URL absolut, `//`, backslash, karakter kontrol, dan halaman login/register/logout).
- Form dilindungi token CSRF per sesi; tombol Keluar memakai POST.
- Validasi inline ada di `app/infosys/validation.py` (server) dan `static/js/auth.js` (peramban); aturannya harus sama.

## Control Panel (UC-IS-04..08)

| Tab | URL | Isi |
|---|---|---|
| Ringkasan | `/infosys/` | Kartu akun, 4 statistik singkat, 5 aktivitas terbaru. Guest melihat ajakan masuk |
| Profil | `/infosys/profil` | Ubah nama, bio (maks. 300), `avatar_url` (https, maks. 500) dengan pratinjau; form terpisah **Ganti kata sandi** (`POST /infosys/profil/sandi`) |
| Log Aktivitas | `/infosys/log?modul=&halaman=` | Tabel dengan filter modul dan paginasi 10 baris |
| Statistik Lintas Modul | `/infosys/statistik` | Kartu: pesanan, kelas diikuti, rata-rata progres, tutorial tersimpan, thread, balasan, kuis lulus, artikel Portal, kategori favorit, aktivitas; rincian aktivitas per modul |
| Pengaturan Keamanan | `/infosys/keamanan?halaman=` | Riwayat login (waktu + IP), peringatan bila ada lebih dari satu IP, tautan ganti kata sandi |

## Aturan penting

- **Data hanya milik pengguna yang login.** Id pengguna selalu dari sesi (`g.user["id"]`), tidak pernah dari query string atau form; semua kueri memakai `WHERE user_id = ?`. `tests/test_panel.py` memakai dua akun untuk membuktikan tidak ada kebocoran (termasuk `?user_id=2`).
- **Riwayat login memakai `activity_logs`** (`action = 'login'`), bukan tabel baru, supaya skema tetap 23 tabel. Skema tidak punya kolom user-agent, jadi yang ditampilkan waktu dan IP.
- **Ganti kata sandi:** kata sandi saat ini diverifikasi; setelah **5 kali salah beruntun**, form dikunci 5 menit (penghitung di sesi, pembatas ringan, bukan pengganti rate-limit server). Berhasil atau gagal dicatat di log; berhasil juga membuat notifikasi.
- Filter `modul` tak dikenal diabaikan (bukan error); nomor halaman dijepit ke rentang sah.
- Waktu ditampilkan WIB (UTC+7); database menyimpan UTC ISO-8601.

Uji: `python -m unittest tests.test_auth tests.test_panel` · panduan manual: `docs/UJI_MANUAL_AUTH.md`, `docs/UJI_MANUAL_PANEL.md`.

########## AKHIR: Modul-Information-System ##########

########## HALAMAN: Modul-E-Commerce ##########

# Modul E-Commerce

**URL:** `/ecommerce/` · **Aksen:** Amber `#F59E0B` · **Layout:** grid kartu produk + filter bar.

Produk berupa kursus/produk digital. **Checkout bersifat simulasi**: tanpa payment gateway, tanpa pengiriman fisik, tanpa pembayaran nyata.

## Fitur

- Katalog produk, pencarian dan filter, detail produk (UC-EC-01..03)
- Keranjang: tambah, ubah jumlah, hapus (UC-EC-04..05)
- Checkout simulasi dengan metode bayar transfer / e-wallet / kartu (UC-EC-06)
- Konfirmasi dan riwayat pesanan (UC-EC-07)
- Pengaturan alamat pengiriman dan metode bayar favorit (UC-EC-08)

## Rute

| Rute | Fungsi |
|---|---|
| `/ecommerce/` | Katalog |
| `/ecommerce/produk/<slug>` | Detail produk |
| `/ecommerce/keranjang` | Keranjang |
| `POST /ecommerce/keranjang/tambah/<product_id>` | Tambah ke keranjang |
| `POST /ecommerce/keranjang/item/<item_id>/jumlah` | Ubah jumlah |
| `POST /ecommerce/keranjang/item/<item_id>/hapus` | Hapus item |
| `/ecommerce/checkout` (GET, POST) | Checkout |
| `/ecommerce/pesanan` | Riwayat pesanan |
| `/ecommerce/pesanan/<order_code>` | Detail/konfirmasi pesanan |
| `/ecommerce/pengaturan` | Alamat dan metode bayar favorit |

## Alur checkout (satu transaksi)

```
Member -> Browser : klik Bayar
Browser -> Flask  : POST /ecommerce/checkout
Flask -> DB       : ambil cart_items milik user
Flask -> Flask    : hitung total, validasi alamat
Flask -> DB       : BEGIN; INSERT orders, order_items
Flask -> DB       : INSERT enrollments (produk bertipe kursus)
Flask -> DB       : DELETE cart_items; INSERT notifications, activity_logs; COMMIT
Flask -> Browser  : redirect /ecommerce/order/<kode>
Browser -> Member : halaman konfirmasi + toast sukses
```

Bila penyimpanan gagal: `ROLLBACK`, toast error, keranjang tetap utuh. Kursus yang dibeli (`enrollments.source = 'order'`) langsung tampil di **Kelas Saya** pada [[E-Learning](https://claude.ai/chat/Modul-E-Learning)](Modul-E-Learning).

Uji: `python -m unittest tests.test_ecommerce`.

########## AKHIR: Modul-E-Commerce ##########

########## HALAMAN: Modul-E-Learning ##########

# Modul E-Learning

**URL:** `/elearning/` · **Aksen:** Biru `#2563EB` · **Layout:** ruang belajar dengan konten utama + **sidebar daftar bab**.

## Fitur

- Daftar kelas dengan filter level (`?level=`), detail kelas, enroll kelas gratis (UC-EL-01..02)
- **Kelas Saya** dengan target belajar hari ini
- **Ruang Belajar**: materi teks atau embed video + sidebar bab, navigasi sebelumnya/berikutnya (UC-EL-03)
- **Tandai Selesai tanpa reload**; progress bar bertransisi 300 ms (UC-EL-04)
- **Kuis** pilihan ganda dan hasil dengan pembahasan (UC-EL-05..06)
- Pengaturan: kecepatan video dan target belajar (UC-EL-07)

`progress_percent` selalu dihitung dari `lesson_progress`. Ruang Belajar dan API progres menolak pengguna yang belum terdaftar.

## Rute

| Rute | Fungsi |
|---|---|
| `/elearning/` (`?level=`) | Daftar kelas (UC-EL-01) |
| `/elearning/kelas/<id>` | Detail kelas; tombol enroll gratis (UC-EL-02) |
| `/elearning/kelas-saya` | Kelas Saya + target belajar hari ini |
| `/elearning/kelas/<id>/materi/<no>` | Ruang Belajar, hanya peserta terdaftar |
| `POST /elearning/api/materi/<id>/selesai` | Tandai/batalkan selesai, JSON + CSRF |
| `/elearning/kelas/<id>/kuis` | Mengerjakan kuis, satu soal per layar |
| `POST /elearning/kelas/<id>/kuis/kumpul` | Kumpulkan jawaban; dinilai di server |
| `/elearning/kelas/<id>/kuis/hasil/<attempt_id>` | Skor, lulus/belum, pembahasan, tombol Coba Lagi; hanya pemilik percobaan |
| `/elearning/pengaturan` | Kecepatan video dan target belajar |

## Kuis dan penilaian

- Soal tampil satu per satu dengan indikator nomor; jawaban sementara disimpan di `localStorage`; dialog konfirmasi bila ada soal kosong.
- **Penilaian hanya di server** (`app/elearning/quiz.py: grade()`): server hanya menerima pilihan `a/b/c/d` per soal dan mengabaikan skor dari klien.
- Halaman pengerjaan **tidak memuat** `correct_option` maupun `explanation`; keduanya baru tampil di halaman hasil setelah percobaan tersimpan di `quiz_attempts`.
- Skor = persen benar dibulatkan ke bawah, sehingga `score >= pass_score` selalu sama dengan keputusan lulus.
- Bila **lulus**: `enrollments.completed_at` diisi (sekali, tidak ditimpa) dan semua materi ditandai selesai, sehingga progres menjadi 100%. Gagal tidak mencabut status selesai.

Uji: `python -m unittest tests.test_elearning tests.test_quiz` · panduan manual: `docs/UJI_MANUAL_ELEARNING.md`, `docs/UJI_MANUAL_KUIS.md`.

########## AKHIR: Modul-E-Learning ##########

########## HALAMAN: Modul-E-Tutorial ##########

# Modul E-Tutorial

**URL:** `/etutorial/` · **Aksen:** Violet `#7C3AED` · **Layout:** tahapan bernomor satu kolom.

## Fitur

- **Daftar tutorial** (`/etutorial/`): filter kategori dan tingkat kesulitan (kombinasi AND; angka tombol mengikuti filter lain), estimasi menit, jumlah langkah, penanda Tersimpan.
- **Halaman tutorial** (`/etutorial/tutorial/<slug>/langkah/<n>`): satu langkah per halaman, stepper Step 1..n dengan tombol Sebelumnya/Berikutnya, bar posisi, dan titik indikator.
- **Blok kode + Salin** (`static/js/copy.js`): toast "Kode disalin"; memakai Clipboard API dengan cadangan `execCommand` untuk `http://` non-aman.
- **Bookmark** (Member): `POST /etutorial/tutorial/<slug>/simpan` (CSRF, idempoten, dicatat di `activity_logs`) dan halaman **Tersimpan** (`/etutorial/tersimpan`).
- **Ukuran font** Kecil/Sedang/Besar (14/16/20 px): Member di `module_settings` (`etutorial` / `font_size` = `sm|md|lg`), Guest di cookie `dke_et_font`. Ukuran Besar punya aturan khusus ponsel: tombol bawah ditumpuk, kode dibungkus baris, target sentuh >= 48 px.

## Keamanan

Semua teks dan kode dari database dicetak lewat autoescape Jinja (tanpa `|safe`/`Markup`); tes memindai template agar tetap begitu.

Uji: `python -m unittest tests.test_etutorial` · panduan manual: `docs/UJI_MANUAL_ETUTORIAL.md`.

########## AKHIR: Modul-E-Tutorial ##########

########## HALAMAN: Modul-Portal ##########

# Modul Portal

**URL:** `/portal/` · **Aksen:** Rose `#E11D48` · **Layout:** artikel *featured* besar di atas, kartu artikel di bawah.

## Fitur

- **Beranda** (`/portal/`): artikel featured (gambar, judul, kutipan, penulis, tanggal, waktu baca) dan kartu artikel. Bila tidak ada featured, artikel terbaru dipakai dan lencananya menjadi "Terbaru".
- **Chip kategori** sebagai filter (`?kategori=<slug>`) lengkap dengan jumlah artikel. Slug tak dikenal diabaikan dengan pemberitahuan.
- **Paginasi** (`?halaman=<n>`, 6 kartu per halaman). Featured hanya di halaman 1 dan tidak pernah dobel di kartu. Nomor halaman di luar rentang dijepit.
- **Empty state**: kategori tanpa artikel dan Portal kosong. Seed sengaja membuat kategori *Kesehatan Digital* tanpa artikel untuk demo.
- **Detail artikel** (`/portal/artikel/<slug>`): waktu baca (kolom `read_minutes`, bila kosong diperkirakan dari panjang teks), penulis (bila kosong "Redaksi DKE"), tanggal WIB, views, dan hingga 3 artikel terkait dari kategori yang sama.
- **Preferensi kategori** (`/portal/pengaturan`, Member): disimpan di `module_settings` (`portal` / `preferred_categories`, slug dipisah koma). Hanya **mengurutkan** (favorit lebih dulu, diberi bintang + teks "(favorit)"), tidak ada artikel yang disembunyikan. Guest diarahkan ke login.

## Views

Bertambah lewat `UPDATE articles SET views = views + 1` (atomik), bawaan **satu kali per sesi peramban** per artikel agar muat ulang tidak menggelembungkan angka; HEAD dan 404 tidak dihitung. Untuk menghitung tiap kunjungan, set `COUNT_ONCE_PER_SESSION = False` di `app/portal/routes.py`.

## Gambar

Semua `<img>` memakai `loading="lazy"`, `decoding="async"`, `width`/`height` (cegah layout bergeser), dan `alt`. Sampul lokal ada di `static/img/portal/` (SVG ringan, satu per artikel + `default.svg`). `cover_url` boleh berisi jalur relatif static atau URL http(s); nilai lain (mis. `javascript:`) diganti sampul bawaan. `static/js/portal.js` mengganti gambar yang gagal dimuat.

## Keamanan

Semua teks dari database lewat autoescape Jinja (tanpa `|safe`/`Markup`; tes memindai template).

Uji: `python -m unittest tests.test_portal` · panduan manual: `docs/UJI_MANUAL_PORTAL.md`.

########## AKHIR: Modul-Portal ##########

########## HALAMAN: Modul-Forum ##########

# Modul Forum

**URL:** `/forum/` · **Aksen:** Teal `#0D9488` · **Layout:** daftar topik + halaman detail thread.

## Fitur

- **Daftar thread** (`/forum/`): judul, kategori, penulis, waktu, jumlah balasan, dilihat, dan lencana **Solved** (ikon centang + kata, bukan hanya warna). 8 thread per halaman.
- **Filter dan urutan:** `?kategori=<slug>`, `?urut=terbaru` (bawaan) atau `?urut=belum-terjawab` (thread tanpa balasan bertanda solusi; balasan paling sedikit lebih dulu). Nilai tak dikenal diabaikan dengan pemberitahuan.
- **Buat thread** (`/forum/buat`, Member): kategori, judul (5-150 karakter), isi (10-5000). Validasi dua lapis: inline di peramban (pesan di bawah field, penghitung karakter) dan ulang di server (422, isian dipertahankan). Draf tersimpan sementara di `sessionStorage`.
- **Detail thread** (`/forum/thread/<id>`): balasan bersarang lewat `posts.parent_post_id`. Di database kedalaman tidak dibatasi, tetapi **tampilan dibatasi 3 tingkat** (`MAX_DISPLAY_LEVEL` di `app/forum/logic.py`); tingkat 4 dst. ditampilkan sejajar tingkat 3 dengan keterangan "Membalas <nama>".
- **Form balas** (Member): meluncur naik (*slide-up* 250 ms), toast sukses; tanpa JavaScript tautan `?balas=<id>#form-balas` tetap berfungsi. Mengikuti `prefers-reduced-motion`.
- **Tandai solusi** (`POST /forum/thread/<id>/solusi`): hanya **pemilik thread** (403 untuk yang lain). Satu solusi per thread, bisa dipindah atau dibatalkan.
- **Ubah/hapus balasan** (`/forum/balasan/<id>/ubah|hapus`): hanya **penulis balasan** (403 untuk orang lain, termasuk pemilik thread). Hapus lewat halaman konfirmasi; balasan anak naik ke induk yang dihapus; bila yang dihapus adalah solusi, thread kembali belum terjawab.
- **Thread Saya** (`/forum/saya`): daftar thread milik sendiri.
- **Pengaturan** (`/forum/pengaturan`): *privasi profil* (Publik / Hanya anggota / Privat) dan *notifikasi balasan* (Aktif / Nonaktif), di `module_settings` (`profile_privacy`, `notify_reply`). Email tidak pernah ditampilkan.

## Notifikasi

Balasan dari anggota lain membuat baris `notifications` untuk penulis thread (tautan langsung ke balasannya) bila diizinkan; belum diatur dianggap diizinkan. Balasan dari penulis thread sendiri tidak membuat notifikasi. Semuanya dalam satu transaksi dengan penyimpanan balasan.

## Keamanan dan aksesibilitas

- Isi pengguna lewat autoescape Jinja (tanpa `|safe`/`Markup`; JavaScript hanya memakai `textContent`).
- Setiap POST memeriksa token CSRF; SQL berparameter; hak ubah/hapus/solusi diperiksa **di server**, bukan hanya dengan menyembunyikan tombol.
- Tombol dan chip minimal 44 px; teks putih memakai teal `#0F766E` (kontras 5,47:1) karena putih di atas `#0D9488` hanya 3,74:1; status tidak hanya warna; fokus terlihat; mendukung Dark Mode dan Mobile View.

Uji: `python -m unittest tests.test_forum` · panduan manual: `docs/UJI_MANUAL_FORUM.md`.

########## AKHIR: Modul-Forum ##########

########## HALAMAN: Analisis-Pengguna ##########

# Analisis Pengguna (User Profile)

Mengikuti struktur modul *Know Your User & Client*. Karena pengguna sebenarnya belum diwawancarai, isi di bawah adalah **asumsi awal** yang perlu divalidasi lewat kuesioner singkat (5-8 calon pengguna).

**Target pengguna:** masyarakat umum dan pembelajar mandiri (*lifelong learners*), usia kira-kira 16-45 tahun, tanpa batasan status formal.

## Masalah yang diselesaikan

1. Layanan belajar, informasi, tutorial, diskusi, dan belanja produk digital tersebar di banyak platform dengan akun dan antarmuka berbeda.
2. Pengguna mudah tersesat (disorientasi) saat berpindah antarmodul atau masuk terlalu dalam ke satu modul.
3. Antarmuka jarang beradaptasi dengan kondisi pengguna (pencahayaan, perangkat, preferensi baca).
4. Pengguna umum non-mahasiswa kurang terlayani oleh sistem yang berorientasi institusi.

## Pengetahuan dan pengalaman

| Aspek | Karakteristik | Implikasi desain |
|---|---|---|
| Tingkat pendidikan | Beragam: SMA/SMK sampai S1+ | Bahasa sederhana; istilah teknis diberi tooltip |
| Kemampuan membaca | Baik di Bahasa Indonesia; istilah Inggris teknis tak selalu dipahami | Label Indonesia, ikon disertai teks, font bacaan dapat diatur |
| Kemampuan mengetik | Bervariasi; banyak lewat keyboard ponsel | Form ringkas, validasi langsung, tipe input tepat |
| Pengetahuan komputer | Pemula-menengah; terbiasa aplikasi ponsel | Pola umum (grid kartu, hamburger, titik sembilan) |
| Pengalaman tugas | Ada yang baru belajar, ada yang *upskilling* | Alur kuis dan kursus berurutan; konten bab pendek |
| Pengalaman sistem | Mengenal marketplace, video, media sosial, forum | Meniru pola dikenal (keranjang, progress bar, kolom komentar) |

## Job dan task

| Aspek | Karakteristik | Implikasi desain |
|---|---|---|
| Penggunaan | Sukarela (*discretionary*) | Antarmuka menarik dan mudah; tanpa paksaan alur |
| Frekuensi | Harian sampai sesekali | *Smart Landing* melanjutkan modul terakhir |
| Kebutuhan tugas | Sedang (pilihan, bukan kritis) | Toleransi kesalahan tinggi; aksi dapat dibatalkan; konfirmasi untuk aksi destruktif |
| Struktur tugas | E-Learning/E-Tutorial terstruktur; Portal/Forum bebas; E-Commerce semi-terstruktur | Layout tiap modul disesuaikan strukturnya |
| Interaksi sosial | Individual dan sosial (Forum) | Fitur sosial dibatasi di Forum |
| Training | Tidak ada | Onboarding singkat, label jelas, empty state informatif |
| Kategori | Non-formal | Semua pengguna terdaftar setara (Admin hanya untuk kurasi konten) |

## Karakteristik fisik

| Aspek | Karakteristik | Implikasi desain |
|---|---|---|
| Penglihatan | Kacamata; kemungkinan buta warna parsial | Kontras teks 4,5:1; status tidak hanya warna; font dapat diatur |
| Pendengaran | Video di tempat tanpa audio | Materi video disertai ringkasan teks |
| Motorik | Umumnya normal; operasi dengan jempol | Area sentuh minimal 44×44 px, aksi utama di jangkauan jempol |
| Usia | Remaja-dewasa | Tata letak bersih, hirarki visual jelas |
| Kenyamanan visual | Belajar lama melelahkan mata | Dark Mode; ukuran dan spasi baris dapat diatur |

## Lingkungan fisik

| Aspek | Kondisi | Implikasi desain |
|---|---|---|
| Pencahayaan | Terang sampai gelap | Sakelar Light/Dark di Top-Bar; menghormati `prefers-color-scheme` |
| Kebisingan | Tempat umum, rumah | Tidak bergantung audio; notifikasi visual (toast) |
| Lokasi/posisi | Meja atau ponsel sambil bergerak | Mobile View satu kolom, dapat dioperasikan satu tangan |
| Koneksi | Bervariasi | Halaman ringan, gambar terkompresi, `loading="lazy"` |
| Gangguan | Sering terinterupsi | Progres tersimpan otomatis; keranjang dan draf tidak hilang |

## Perangkat dan alat

| Aspek | Kondisi | Implikasi desain |
|---|---|---|
| Perangkat | Smartphone Android (dominan), laptop, tablet | Grid 3×2 di desktop, 1 kolom di mobile |
| OS/browser | Android/Windows; Chrome, Edge, Firefox | Hanya fitur web standar; uji di Chrome + satu browser lain |
| Input | Layar sentuh, keyboard, mouse | Navigasi keyboard (fokus terlihat), target sentuh besar |
| Layar | 360 px sampai 1920 px | Titik uji: 360, 768, 1280 px |
| Software | Hanya browser | Semua fungsi tanpa plugin |

## Persona

| Persona | Profil | Tujuan di DKE | Kebutuhan kunci |
|---|---|---|---|
| **Rina, 20, mahasiswa** | Ponsel, belajar malam hari | Belajar Python dasar, tanya di forum | Dark Mode, progres tersimpan, kuis singkat |
| **Budi, 32, karyawan** | Laptop kantor + ponsel, waktu terbatas | *Upskilling*, beli kursus, baca artikel | Akses cepat ke modul terakhir, checkout mudah |
| **Sinta, 45, pembelajar mandiri** | Kemampuan komputer sedang, penglihatan menurun | Mengikuti tutorial langkah demi langkah | Font besar, kontras tinggi, langkah bernomor |

########## AKHIR: Analisis-Pengguna ##########

########## HALAMAN: Spesifikasi-Fungsional ##########

# Spesifikasi Fungsional

## Pendekatan analisis

- **Utama:** UML (Use Case, Scenario, Activity, Sequence, Class).
- **Pendukung:** ERD, Kamus Data, Diagram Konteks, dan DFD level 1, sehingga laporan dan presentasi sama-sama terpenuhi.

## Aktor

| Aktor | Deskripsi | Hak akses |
|---|---|---|
| **Guest** | Pengunjung belum login | Hanya melihat: katalog E-Commerce, daftar kelas, E-Tutorial, Portal, daftar thread Forum. Untuk berinteraksi diarahkan ke login, lalu dikembalikan ke halaman semula |
| **Member** | Pengguna terdaftar | Seluruh fitur 6 modul sesuai pengaturan miliknya |
| **Admin** | Pengelola konten | Kurasi konten dan moderasi (MVP: lewat `seed.py` dan satu halaman admin minimal) |

## Daftar use case

Prioritas: **M** = Must (wajib demo), **S** = Should, **C** = Could (dibuang lebih dulu bila waktu mepet).

### Platform (Beranda dan Navigasi)

| ID | Use case | Aktor | Prioritas |
|---|---|---|---|
| UC-PL-01 | Melihat Beranda 6 kotak (Dashboard Launcher) | Member | M |
| UC-PL-02 | Berpindah modul via App Switcher | Member | M |
| UC-PL-03 | Melanjutkan modul terakhir (Smart Landing) | Member | S |
| UC-PL-04 | Mengganti tema Light/Dark | Guest, Member | M |
| UC-PL-05 | Mengganti mode tampilan Desktop/Mobile | Guest, Member | M |
| UC-PL-06 | Melihat dan membuka notifikasi | Member | S |

### Information System

| ID | Use case | Aktor | Prioritas |
|---|---|---|---|
| UC-IS-01 | Registrasi akun | Guest | M |
| UC-IS-02 | Login | Guest | M |
| UC-IS-03 | Logout | Member | M |
| UC-IS-04 | Mengelola profil | Member | M |
| UC-IS-05 | Mengubah kata sandi | Member | S |
| UC-IS-06 | Melihat log aktivitas | Member | M |
| UC-IS-07 | Melihat ringkasan statistik lintas modul | Member | M |
| UC-IS-08 | Mengatur pengaturan global dan keamanan (log login) | Member | M |

### E-Commerce

| ID | Use case | Aktor | Prioritas |
|---|---|---|---|
| UC-EC-01 | Menjelajahi katalog produk | Guest, Member | M |
| UC-EC-02 | Mencari dan memfilter produk | Guest, Member | M |
| UC-EC-03 | Melihat detail produk | Guest, Member | M |
| UC-EC-04 | Menambah produk ke keranjang | Member | M |
| UC-EC-05 | Mengubah jumlah / menghapus item keranjang | Member | M |
| UC-EC-06 | Checkout (simulasi pembayaran) | Member | M |
| UC-EC-07 | Melihat konfirmasi dan riwayat pesanan | Member | M |
| UC-EC-08 | Mengatur alamat pengiriman | Member | S |

### E-Learning

| ID | Use case | Aktor | Prioritas |
|---|---|---|---|
| UC-EL-01 | Melihat daftar kelas | Guest, Member | M |
| UC-EL-02 | Mengikuti kelas gratis (enroll) | Member | M |
| UC-EL-03 | Mempelajari materi (teks/video) | Member | M |
| UC-EL-04 | Menandai materi selesai dan melihat progres | Member | M |
| UC-EL-05 | Mengerjakan kuis pilihan ganda | Member | M |
| UC-EL-06 | Melihat hasil kuis dan pembahasan | Member | M |
| UC-EL-07 | Mengatur kecepatan video dan target belajar | Member | S |

### E-Tutorial

| ID | Use case | Aktor | Prioritas |
|---|---|---|---|
| UC-ET-01 | Menelusuri daftar tutorial | Guest, Member | M |
| UC-ET-02 | Mengikuti langkah tutorial (Step 1, 2, dst.) | Guest, Member | M |
| UC-ET-03 | Menyalin snippet kode | Guest, Member | S |
| UC-ET-04 | Menyimpan tutorial (bookmark) | Member | S |
| UC-ET-05 | Mengatur ukuran font bacaan | Guest, Member | S |

### Portal

| ID | Use case | Aktor | Prioritas |
|---|---|---|---|
| UC-PT-01 | Membaca artikel featured dan daftar artikel | Guest, Member | M |
| UC-PT-02 | Memfilter artikel per kategori | Guest, Member | M |
| UC-PT-03 | Membaca detail artikel | Guest, Member | M |
| UC-PT-04 | Mengatur preferensi kategori | Member | S |

### Forum

| ID | Use case | Aktor | Prioritas |
|---|---|---|---|
| UC-FR-01 | Melihat daftar topik/thread | Guest, Member | M |
| UC-FR-02 | Membuat thread baru | Member | M |
| UC-FR-03 | Melihat detail thread | Guest, Member | M |
| UC-FR-04 | Membalas thread / komentar | Member | M |
| UC-FR-05 | Menandai balasan sebagai solusi | Member (pemilik thread) | S |
| UC-FR-06 | Mengatur privasi dan notifikasi balasan | Member | S |

### Admin

| ID | Use case | Aktor | Prioritas |
|---|---|---|---|
| UC-AD-01 | Mengelola konten (via halaman minimal atau seed) | Admin | C |
| UC-AD-02 | Memoderasi thread dan balasan | Admin | C |

## Use case scenario (kasus kunci)

### UC-IS-02 Login

| Elemen | Isi |
|---|---|
| Aktor | Guest |
| Pra-kondisi | Akun sudah terdaftar |
| Alur utama | 1) Guest membuka halaman login. 2) Mengisi email dan kata sandi. 3) Sistem memvalidasi format. 4) Sistem mencocokkan hash kata sandi. 5) Sistem membuat sesi dan mencatat `activity_logs`. 6) Sistem membuka Beranda 6 kotak atau menawarkan Lanjutkan ke modul terakhir sesuai `landing_mode`. |
| Alur alternatif | 3a) Format salah: pesan error di bawah kolom. 4a) Kredensial salah: toast error, fokus kembali ke kata sandi. 5a) Dari halaman terlindungi: setelah login dikembalikan ke halaman tersebut. |
| Pasca-kondisi | Sesi aktif; Top-Bar menampilkan nama pengguna |

### UC-EC-06 Checkout (simulasi)

| Elemen | Isi |
|---|---|
| Aktor | Member |
| Pra-kondisi | Keranjang tidak kosong |
| Alur utama | 1) Member menekan Checkout. 2) Sistem menampilkan ringkasan item, total, dan alamat. 3) Member memilih metode pembayaran simulasi. 4) Member menekan Bayar. 5) Sistem membuat `orders` dan `order_items`, mengosongkan keranjang. 6) Untuk produk bertipe kursus, sistem membuat `enrollments`. 7) Sistem menampilkan konfirmasi dengan kode pesanan dan toast sukses. |
| Alur alternatif | 1a) Keranjang kosong: tombol dinonaktifkan dengan penjelasan. 2a) Alamat kosong: field wajib disorot. 5a) Gagal simpan: rollback, toast error, keranjang tetap utuh. |
| Pasca-kondisi | Pesanan tercatat; kursus yang dibeli tersedia di E-Learning |

### UC-EL-05 Mengerjakan kuis

| Elemen | Isi |
|---|---|
| Aktor | Member |
| Pra-kondisi | Member terdaftar di kelas |
| Alur utama | 1) Membuka kuis dari sidebar kelas. 2) Soal tampil satu per satu dengan indikator nomor. 3) Memilih jawaban. 4) Menekan Kumpulkan. 5) Sistem menghitung skor dan menyimpan `quiz_attempts`. 6) Menampilkan skor, status lulus/tidak, dan pembahasan. |
| Alur alternatif | 4a) Ada soal belum dijawab: dialog konfirmasi. 6a) Tidak lulus: tombol Coba Lagi. |
| Pasca-kondisi | Hasil tersimpan; bila lulus, kursus ditandai selesai |

### UC-FR-04 Membalas thread

| Elemen | Isi |
|---|---|
| Aktor | Member |
| Pra-kondisi | Thread ada; Member sudah login |
| Alur utama | 1) Membuka detail thread. 2) Menulis balasan. 3) Menekan Kirim. 4) Sistem memvalidasi isi. 5) Menyimpan `posts` dan membuat `notifications` untuk penulis thread (jika diizinkan). 6) Balasan muncul dengan animasi slide-up dan toast sukses. |
| Alur alternatif | 2a) Guest: diarahkan ke login lalu kembali ke thread. 4a) Isi kosong: pesan error inline. |
| Pasca-kondisi | Balasan tampil; penulis thread mendapat notifikasi |

## Alur kerja utama tiap modul

| Modul | Alur |
|---|---|
| Platform | Buka situs → (belum login) Login/Registrasi → Beranda 6 kotak → pilih modul → bekerja → App Switcher/Home → modul lain atau Logout |
| Information System | Control Panel → pilih tab → ubah data → validasi → simpan → toast |
| E-Commerce | Katalog → cari/filter → detail → keranjang → checkout → pilih pembayaran → bayar (simulasi) → konfirmasi |
| E-Learning | Daftar kelas → detail → enroll → ruang belajar → baca/tonton → tandai selesai → kuis akhir → hasil → kursus selesai |
| E-Tutorial | Daftar → pilih tutorial → Step 1 → Step 2 → ... → selesai (opsional bookmark) |
| Portal | Beranda portal → filter kategori → baca artikel → artikel terkait |
| Forum | Daftar thread → buat/buka thread → baca balasan → balas → (pemilik) tandai solusi → notifikasi |

## Diagram konteks dan DFD level 1

**Diagram konteks:** satu proses **0 - Sistem DKE** dengan dua entitas eksternal.

| Entitas | Data masuk | Data keluar |
|---|---|---|
| Pengguna (Guest/Member) | Registrasi, kredensial, pengaturan, pencarian/filter, item keranjang, data checkout, jawaban kuis, thread dan balasan | Halaman modul, konfirmasi pesanan, progres, hasil kuis, notifikasi, log dan statistik |
| Admin | Data konten, perintah moderasi | Daftar konten, laporan moderasi |

**Data store:** D1 users/settings · D2 logs/notifications · D3 produk/keranjang/pesanan · D4 kursus/materi/progres/kuis · D5 tutorial · D6 artikel · D7 thread/posts · D8 categories

| Proses | Input | Output | Data store |
|---|---|---|---|
| 1.0 Autentikasi dan Pengaturan | Registrasi, login, profil, pengaturan | Sesi, profil, pengaturan tersimpan | D1, D2 |
| 2.0 E-Commerce | Pencarian, item keranjang, data checkout | Katalog, keranjang, konfirmasi pesanan | D3, D8, D4 |
| 3.0 E-Learning | Pilihan kelas, penanda selesai, jawaban kuis | Materi, progres, skor | D4, D8 |
| 4.0 E-Tutorial | Pilihan tutorial, bookmark | Langkah tutorial, daftar tersimpan | D5, D8 |
| 5.0 Portal | Pilihan kategori | Artikel dan daftar artikel | D6, D8 |
| 6.0 Forum | Thread baru, balasan | Daftar thread, detail thread | D7, D8 |
| 7.0 Log dan Notifikasi | Peristiwa dari proses 1.0-6.0 | Log aktivitas, notifikasi, statistik | D2 |

## Class diagram (ringkas)

| Class | Atribut kunci | Method utama | Relasi |
|---|---|---|---|
| User | id, full_name, email, role | set_password(), check_password() | 1-N ke Order, Enrollment, Thread, Post |
| UserSetting | theme, view_mode, landing_mode, last_module | touch_module() | 1-1 dengan User |
| Product | name, price, product_type | is_course() | N-1 Category, N-1 Course (opsional) |
| CartItem | qty | subtotal() | N-1 User, N-1 Product |
| Order | order_code, total, status | place_from_cart() | 1-N OrderItem |
| Course | title, level | lesson_count() | 1-N Lesson, 1-N Quiz |
| Enrollment | source, enrolled_at | progress_percent() | N-1 User, N-1 Course |
| Quiz | pass_score | grade(answers) | 1-N QuizQuestion |
| Tutorial | title, difficulty | - | 1-N TutorialStep |
| Article | title, is_featured | - | N-1 Category, N-1 User |
| Thread | title, is_solved | mark_solved(post) | 1-N Post |
| Post | body, parent_post_id | - | N-1 Thread, N-1 User |

########## AKHIR: Spesifikasi-Fungsional ##########

########## HALAMAN: Perancangan-Antarmuka ##########

# Perancangan Antarmuka

## Struktur menu

```
DKE
├── [Publik / Guest]
│   Login | Registrasi | Portal (baca) | E-Tutorial (baca)
│   Katalog E-Commerce (lihat) | Daftar Kelas (lihat) | Forum (lihat)
│
├── [Global Top-Bar] (menempel di semua halaman)
│   App Switcher (9 titik) | Home Platform | Judul modul aktif
│   Sakelar Tema | Pengalih Desktop/Mobile | Notifikasi | Menu Profil
│
├── Beranda 6 Kotak (Dashboard Launcher)
│   [Lanjutkan modul terakhir]
│   Information System | E-Commerce | E-Learning
│   E-Tutorial | Portal | Forum
│
├── 1 Information System: Ringkasan | Profil | Log Aktivitas | Statistik | Pengaturan (Keamanan)
├── 2 E-Commerce: Katalog | Detail | Keranjang | Checkout | Konfirmasi | Pesanan Saya | Pengaturan (Alamat)
├── 3 E-Learning: Daftar Kelas | Detail | Ruang Belajar | Kuis | Hasil Kuis | Kelas Saya | Pengaturan
├── 4 E-Tutorial: Daftar | Tutorial (Step 1..n) | Tersimpan | Pengaturan (Ukuran font)
├── 5 Portal: Beranda Portal | Kategori | Detail Artikel | Pengaturan (Preferensi kategori)
└── 6 Forum: Daftar Topik | Buat Thread | Detail Thread + Balasan | Thread Saya | Pengaturan
```

## Navigasi 3 level

Sistem anti-disorientasi. Level 1 dan 2 tampil **otomatis** dari hierarki di `app/navigation.py`.

| Level | Tujuan | Mekanisme | Aturan |
|---|---|---|---|
| **1** | Kembali ke halaman sebelumnya | Tombol "← Kembali" kontekstual | Hanya di halaman turunan; tujuan ditentukan hierarki halaman, **bukan** riwayat browser, agar konsisten |
| **2** | Kembali ke dashboard modul | Breadcrumb (mis. E-Learning > Python Dasar > Materi 1) | Tiap segmen dapat diklik kecuali halaman aktif; di mobile disingkat `... > Materi 1`, tombol `...` membuka jenjang tersembunyi |
| **3** | Kembali ke Beranda 6 kotak | Top-Bar: **App Switcher** (9 titik) dan **Home** | Selalu terlihat (sticky); App Switcher membuka panel 6 ikon untuk berpindah langsung |

Aturan tambahan: modul aktif ditandai di App Switcher; halaman yang butuh login mengarahkan ke login lalu **kembali ke halaman asal**; `last_module` dan `last_path` diperbarui tiap pindah halaman agar Smart Landing akurat.

## Layout khas tiap modul

| Modul | Layout | Komponen khas | Aksen |
|---|---|---|---|
| Information System | Control panel: sidebar tab kiri, panel kanan | Form profil, tabel log, kartu statistik | Indigo `#4F46E5` |
| E-Commerce | Grid kartu produk + filter bar | Gambar, harga, tombol Tambah ke keranjang, ikon keranjang bertanda jumlah | Amber `#F59E0B` |
| E-Learning | Ruang belajar: konten utama + sidebar bab | Progress bar, pemutar materi, kuis | Biru `#2563EB` |
| E-Tutorial | Tahapan bernomor satu kolom | Stepper Step 1..n, blok kode + tombol salin | Violet `#7C3AED` |
| Portal | Featured besar di atas, kartu di bawah | Chip kategori, waktu baca | Rose `#E11D48` |
| Forum | Daftar topik + detail thread | Avatar, jumlah balasan, lencana Solved, form balasan | Teal `#0D9488` |

Aksen warna dipakai kecil (garis atas kartu, ikon, badge) dan **tidak menjadi satu-satunya pembeda**; nama modul selalu ditulis.

## Wireframe Beranda (desktop, grid 3×2)

```
+--------------------------------------------------------------------+
| [:::] [DKE] Beranda            [Tema] [Desk/Mob] [Bell] [Rina v]   |
+--------------------------------------------------------------------+
| Halo, Rina   [ Lanjutkan: E-Learning > Python Dasar > Materi 3 ]   |
|                                                                    |
|  +----------------+  +----------------+  +----------------+        |
|  | Information Sys|  | E-Commerce     |  | E-Learning     |        |
|  | 12 aktivitas   |  | 2 item keranjang| | Python 45% ==-- |        |
|  +----------------+  +----------------+  +----------------+        |
|  +----------------+  +----------------+  +----------------+        |
|  | E-Tutorial     |  | Portal         |  | Forum          |        |
|  | 3 tersimpan    |  | Artikel terbaru|  | 2 balasan baru |        |
|  +----------------+  +----------------+  +----------------+        |
+--------------------------------------------------------------------+
```

Mobile (satu kolom): kartu ditumpuk; App Switcher tetap di kiri atas; tombol Lanjutkan menjadi banner di atas kartu.

## Design token

| Token | Light | Dark |
|---|---|---|
| Latar halaman | `#F8FAFC` | `#0F172A` |
| Permukaan kartu | `#FFFFFF` | `#1E293B` |
| Teks utama | `#0F172A` | `#E2E8F0` |
| Border | `#E2E8F0` | `#334155` |
| Primer (Indigo) | `#4F46E5` | `#818CF8` |
| Header / hero (Deep Blue) | `#1E3A8A` | `#1E3A8A` |
| Aksen sukses (Emerald) | fill `#10B981`; teks `#047857` | fill `#34D399` |

> Emerald `#10B981` di atas putih tidak memenuhi kontras 4,5:1 untuk teks, jadi teks memakai `#047857` dan `#10B981` hanya untuk isi/ikon.

**Tipografi:** Inter (fallback `system-ui`); teks dasar 16 px, tinggi baris 1,6; ukuran font E-Tutorial dapat dipilih Kecil/Sedang/Besar.

## Micro-interactions (150-300 ms)

| Elemen | Efek | Durasi |
|---|---|---|
| Kartu beranda | Hover lift + glow | 200 ms |
| Tombol | Tactile click (`active:scale-95`) | 150 ms |
| Halaman/konten | Fade-in + slide-up | 300 ms |
| Ikon tema | Rotasi saat berganti | 300 ms |
| Toast | Masuk dari kanan atas, hilang otomatis 3-4 detik | 200 ms |
| Progress bar | Lebar bertransisi | 300 ms |

Semua animasi menghormati `prefers-reduced-motion`.

## Pengaturan hierarkis

| Tingkat | Lokasi | Isi |
|---|---|---|
| **Global** | Beranda / menu profil Top-Bar | Tema (Light/Dark/Sistem), mode tampilan, mode landing, profil akun |
| Information System | Tab Keamanan | Log login, ganti kata sandi |
| E-Commerce | Tab Pengaturan | Alamat pengiriman, metode bayar favorit |
| E-Learning | Tab Pengaturan | Kecepatan video, target belajar (menit/hari) |
| E-Tutorial | Tab Pengaturan | Ukuran font bacaan |
| Portal | Tab Pengaturan | Preferensi kategori |
| Forum | Tab Pengaturan | Privasi profil, notifikasi balasan |

## Perancangan pesan

| Jenis | Contoh | Komponen |
|---|---|---|
| Validasi inline | Email belum valid. Contoh: nama@email.com | Teks di bawah field + ikon |
| Validasi | Kata sandi minimal 8 karakter. | Teks di bawah field |
| Error | Email atau kata sandi salah. Periksa kembali dan coba lagi. | Toast merah |
| Sukses | Produk ditambahkan ke keranjang. | Toast hijau |
| Sukses | Pesanan DKE-20261112-0001 berhasil dibuat. | Halaman konfirmasi + toast |
| Informasi | Progres belajar tersimpan otomatis. | Toast biru |
| Peringatan | Masih ada soal yang belum dijawab. Kumpulkan sekarang? | Dialog konfirmasi |
| Konfirmasi | Hapus balasan ini? Tindakan ini tidak dapat dibatalkan. | Dialog Hapus / Batal |
| Empty state | Keranjang masih kosong. Jelajahi katalog untuk mulai. | Ilustrasi + tombol aksi |
| 404 | Halaman tidak ditemukan. Kembali ke Beranda. | Tombol ke Beranda |

Prinsip: spesifik, ramah, menyebut solusi, tidak menyalahkan pengguna, Bahasa Indonesia. **Tidak ada `alert()` bawaan browser.**

## Jaringan semantik

Jenis relasi: *is-a*, *has / part-of*, *leads-to*, *uses*, *triggers*, *affects*.

| No | Node asal | Relasi | Node tujuan |
|---|---|---|---|
| 1 | Guest, Member, Admin | is-a | Pengguna |
| 2 | Pengguna | uses | Platform DKE |
| 3 | Platform DKE | has | Global Top-Bar |
| 4 | Platform DKE | has | Beranda 6 Kotak |
| 5 | Platform DKE | has | 6 Modul Independen |
| 6 | Platform DKE | has | Pengaturan Hierarkis |
| 7 | Global Top-Bar | has | Home, App Switcher, Sakelar Tema, Pengalih Tampilan, Notifikasi, Menu Profil |
| 8 | Home | leads-to | Beranda 6 Kotak |
| 9 | App Switcher | leads-to | Setiap Modul |
| 10 | Beranda 6 Kotak | has | Widget Ringkas Tiap Modul |
| 11 | Kotak Modul | leads-to | Modul terkait |
| 12 | Modul | has | Breadcrumb dan Tombol Kembali |
| 13 | Pengaturan Global | part-of | Pengaturan Hierarkis |
| 14 | Pengaturan Modul | part-of | Pengaturan Hierarkis |
| 15 | Information System | has | Autentikasi, Profil, Log Aktivitas, Statistik |
| 16 | Autentikasi | uses | Seluruh Modul (tanpa login ulang) |
| 17 | Seluruh Aktivitas Modul | leads-to | Log Aktivitas |
| 18 | E-Commerce | has | Katalog, Keranjang, Checkout |
| 19 | Katalog | leads-to | Detail Produk → Keranjang → Checkout → Konfirmasi |
| 20 | Produk Kursus | triggers | Pendaftaran Kelas di E-Learning |
| 21 | E-Learning | has | Kelas |
| 22 | Kelas | has | Materi, Kuis |
| 23 | Materi Selesai | triggers | Pembaruan Progres |
| 24 | E-Tutorial | has | Tutorial |
| 25 | Tutorial | has | Langkah Bernomor; Langkah has Snippet |
| 26 | Portal | has | Artikel Featured, Artikel |
| 27 | Artikel | part-of | Kategori |
| 28 | Forum | has | Thread |
| 29 | Thread | has | Balasan |
| 30 | Balasan | triggers | Notifikasi |
| 31 | Notifikasi | leads-to | Thread terkait (via Top-Bar) |
| 32 | Tema | affects | Seluruh Halaman |

Versi diagram ringkas:

```mermaid
graph TD
    U[Pengguna: Guest / Member / Admin] -->|uses| P[Platform DKE]
    P -->|has| TB[Global Top-Bar]
    P -->|has| B[Beranda 6 Kotak]
    P -->|has| S[Pengaturan Hierarkis]
    TB -->|has| H[Home]
    TB -->|has| AS[App Switcher]
    H -->|leads-to| B
    AS -->|leads-to| M
    B -->|leads-to| M[6 Modul]
    M --> IS[Information System]
    M --> EC[E-Commerce]
    M --> EL[E-Learning]
    M --> ET[E-Tutorial]
    M --> PO[Portal]
    M --> FO[Forum]
    EC -->|"produk kursus triggers"| EL
    EL -->|"materi selesai triggers"| PR[Progres]
    FO -->|"balasan triggers"| N[Notifikasi]
    N -->|leads-to| FO
    M -->|leads-to| LOG[Log Aktivitas]
    LOG --> IS
```

## Delapan aturan emas Shneiderman

| Prinsip | Wujud di DKE |
|---|---|
| Konsistensi | Komponen, ikon, dan posisi Top-Bar sama di semua modul |
| Kegunaan universal | Light/Dark, ukuran font, Mobile View, kontras tinggi, navigasi keyboard |
| Umpan balik informatif | Toast, progress bar, status keranjang, indikator soal kuis |
| Dialog dengan penutup | Halaman konfirmasi pesanan, hasil kuis, toast kirim balasan |
| Pencegahan kesalahan | Validasi inline, tombol nonaktif saat belum valid, konfirmasi aksi destruktif |
| Pembalikan aksi mudah | Hapus item keranjang, ubah pengaturan kapan saja, tombol Kembali |
| Kendali di pengguna | Smart Landing dapat dimatikan, tema dan tampilan manual |
| Kurangi beban memori | Breadcrumb, App Switcher, progres tersimpan, modul terakhir diingat |

########## AKHIR: Perancangan-Antarmuka ##########

########## HALAMAN: Keamanan-dan-Pengujian ##########

# Keamanan dan Pengujian

## Praktik keamanan

- **Kata sandi** disimpan sebagai hash (`werkzeug.security.generate_password_hash`), tidak pernah dalam bentuk asli dan tidak dikirim balik ke HTML.
- **SQL berparameter** di seluruh kueri; tidak ada string formatting untuk SQL (termasuk `module_key` dan `setting_key`).
- **Autoescape Jinja2 aktif**; template tidak memakai `|safe` atau `Markup` (tes memindai template). JavaScript untuk konten pengguna memakai `textContent`.
- **CSRF**: token per sesi di setiap POST; tombol Keluar memakai POST.
- **Open redirect**: parameter `next` hanya menerima jalur lokal (`is_safe_next()`).
- **Otorisasi di server**: data selalu difilter dengan `user_id` dari sesi; hak ubah/hapus/solusi (Forum), kepemilikan percobaan kuis, dan akses Ruang Belajar diperiksa di server.
- **Penilaian kuis di server**: klien tidak dapat mengirim skor; jawaban benar dan pembahasan tidak dimuat di halaman pengerjaan.
- **Pembatas percobaan** ganti kata sandi: 5 kali salah → kunci 5 menit (pembatas ringan berbasis sesi).
- **`SECRET_KEY`** dibaca dari `DKE_SECRET_KEY`; ganti nilai bawaan di luar pengembangan.
- **Transaksi atomik** untuk checkout, registrasi, dan balasan forum + notifikasi.
- Sampul artikel: skema URL berbahaya (mis. `javascript:`) diganti sampul bawaan.

> Catatan: DKE adalah proyek akademik berskala MVP dengan SQLite satu berkas; tidak ditujukan untuk beban pengguna bersamaan yang tinggi atau produksi tanpa penguatan tambahan (rate-limit server, HTTPS, dsb.).

## Tes otomatis

```bash
python -m unittest discover -s tests -v          # semua tes
python -m unittest tests.test_forum              # satu modul
```

| Berkas tes | Cakupan |
|---|---|
| `test_auth.py` | Registrasi, login, logout, validasi, `next` aman |
| `test_launcher_nav.py` | Beranda, widget, Smart Landing, navigasi 3 level |
| `test_panel.py` | Control Panel Information System, isolasi data antarpengguna |
| `test_ecommerce.py` | Katalog, keranjang, checkout, pesanan |
| `test_elearning.py` | Kelas, enroll, progres |
| `test_quiz.py` | Penilaian kuis, hasil, kelulusan |
| `test_etutorial.py` | Tutorial, bookmark, ukuran font |
| `test_portal.py` | Artikel, filter, paginasi, views, preferensi |
| `test_forum.py` | Thread, balasan bersarang, solusi, hak akses, notifikasi |
| `test_integration.py` | Notifikasi, Smart Landing, statistik, pengaturan lintas modul |

Tes menjaga aturan arsitektur, antara lain: tidak ada `|safe`/`Markup` di template, modul tidak menulis SQL `module_settings` sendiri, dan setiap halaman GET modul punya node navigasi.

## Uji manual

Skenario langkah demi langkah ada di folder `docs/` repositori:

| Berkas | Topik |
|---|---|
| `UJI_MANUAL_AUTH.md` | Registrasi, login, logout |
| `UJI_MANUAL_PANEL.md` | Control Panel Information System |
| `UJI_MANUAL_ELEARNING.md` | Kelas dan Ruang Belajar |
| `UJI_MANUAL_KUIS.md` | Kuis |
| `UJI_MANUAL_ETUTORIAL.md` | E-Tutorial |
| `UJI_MANUAL_PORTAL.md` | Portal |
| `UJI_MANUAL_FORUM.md` | Forum |
| `UJI_MANUAL_INTEGRASI.md` | Integrasi lintas modul |
| `PERUBAHAN_INTEGRASI.md` | Ringkasan perubahan integrasi dan ketidakkonsistenan yang diperbaiki |

## Titik uji responsif

Uji di lebar **360 px** (ponsel), **768 px** (tablet), dan **1280 px** (desktop) pada Chrome/Edge dan satu browser lain (Firefox), termasuk Light/Dark Mode dan Mobile View paksa.

## Evaluasi kebergunaan (opsional)

Kuesioner **SUS** dengan 5-8 responden untuk memvalidasi user profile dan antarmuka.

########## AKHIR: Keamanan-dan-Pengujian ##########

########## HALAMAN: Roadmap-dan-Pengumpulan ##########

# Roadmap dan Pengumpulan

## Status pengembangan

Fase 0 skeleton ✅ → `schema.sql` + `seed.py` ✅ → Fase 1 fondasi tampilan dan autentikasi ✅ → Fase 2 Control Panel Information System ✅ → E-Commerce, E-Learning, E-Tutorial, Portal, Forum ✅ → integrasi lintas modul ✅ → **Fase 6 QA dan laporan** (berjalan).

## Roadmap rencana (solo developer)

Rencana 6 minggu + buffer 3-5 hari, asumsi 3-4 jam kerja per hari. Bila waktu singkat, pertahankan urutan fase dan potong fitur menurut [[urutan pemotongan](https://claude.ai/chat/8d9fe0d9-2aee-409d-8774-b3dca3eacaf8#urutan-pemotongan-fitur)](#urutan-pemotongan-fitur), **jangan mengurangi jumlah modul**.

| Fase | Durasi | Fokus | Definition of Done |
|---|---|---|---|
| 0. Persiapan | 2-3 hari | Konfirmasi ke dosen, repo Git, virtualenv, skeleton Flask dengan 7 blueprint, `schema.sql`, `seed.py` minimal | `python run.py` berjalan; tiap modul menampilkan halaman kosong; database terbentuk |
| 1. Fondasi dan Proposal | Minggu 1 | Proposal; `base.html`, Top-Bar, App Switcher, Light/Dark, Desktop/Mobile, toast; registrasi, login, logout; Beranda 6 kotak | Login membawa ke Beranda; tema dan tampilan tersimpan; **Proposal siap** |
| 2. Information System + E-Commerce | Minggu 2 | Control Panel; katalog, filter, detail, keranjang, checkout simulasi, riwayat | Alur belanja sampai konfirmasi berjalan; log tercatat |
| 3. E-Learning | Minggu 3 | Kelas, enroll, ruang belajar, progres, kuis, integrasi pembelian → enrollment | Satu kelas lengkap dapat diselesaikan sampai lulus kuis |
| 4. E-Tutorial + Portal | Minggu 4 | Tutorial bernomor + snippet; portal featured + kategori | Masing-masing punya seed dan layout khas |
| 5. Forum + Integrasi | Minggu 5 | Thread, balasan, notifikasi; Smart Landing; widget Beranda; pengaturan per modul; statistik lintas modul | 6 modul terhubung; skenario demo lengkap berjalan |
| 6. QA, Evaluasi, Dokumen, Presentasi | Minggu 6 | Uji 360/768/1280 px dan dua browser; seed lengkap; SUS (opsional); laporan final; slide; rekaman demo cadangan | **Paket pengumpulan siap** |
| Buffer | 3-5 hari | Perbaikan bug, rapikan laporan | Dipakai bila perlu |

Estimasi kasar: fondasi ±20 jam · Information System ±10 · E-Commerce ±16 · E-Learning ±20 · E-Tutorial ±7 · Portal ±7 · Forum ±13 · integrasi ±10 · QA ±10 · dokumen dan slide ±25. **Total ±140 jam.**

## Definition of Done per modul

| Modul | Minimum agar dianggap selesai (semua prioritas M) |
|---|---|
| Platform | Beranda 6 kotak, Top-Bar, App Switcher, tema, tampilan, toast |
| Information System | Registrasi, login, profil, log aktivitas, statistik, pengaturan keamanan |
| E-Commerce | Katalog + filter, detail, keranjang, checkout, konfirmasi dan riwayat |
| E-Learning | Daftar kelas, enroll, materi, progres, kuis dan hasil |
| E-Tutorial | Daftar, langkah bernomor, snippet |
| Portal | Featured + kartu, filter kategori, detail artikel |
| Forum | Daftar thread, buat thread, detail, balas |

## Urutan pemotongan fitur

Bila waktu mepet, buang dari yang pertama: (1) fitur Admin (C) → (2) bookmark dan salin snippet → (3) preferensi kategori Portal → (4) tandai solusi Forum → (5) notifikasi → (6) Smart Landing otomatis (cukup tombol Lanjutkan) → (7) uji SUS. Semua modul tetap harus ada dan berfungsi pada level M.

## Skrip demo (±8-10 menit)

| Langkah | Aksi | Yang ditunjukkan |
|---|---|---|
| 1 | Buka sebagai Guest, jelajahi Portal | Akses baca tanpa login |
| 2 | Registrasi, lalu login | Autentikasi terpusat, toast |
| 3 | Beranda 6 kotak; ganti Dark Mode; ganti Mobile View | Pengaturan global, responsif |
| 4 | E-Commerce: filter, tambah keranjang, checkout | Alur transaksi simulasi |
| 5 | E-Learning: kursus yang baru dibeli sudah terdaftar | Integrasi lintas modul |
| 6 | Pelajari materi, lihat progres naik, kerjakan kuis | Progres dan evaluasi |
| 7 | E-Tutorial: Step 1-3, salin snippet, ubah ukuran font | Pengaturan modul |
| 8 | Forum: buat thread, balas | Interaksi sosial, notifikasi |
| 9 | App Switcher dan breadcrumb untuk berpindah modul | Navigasi 3 level |
| 10 | Keluar, login lagi: tawaran melanjutkan modul terakhir; buka Information System | Smart Landing, log lintas modul |

Gunakan akun `demo@dke.test` (lihat [[Instalasi dan Menjalankan](https://claude.ai/chat/Instalasi-dan-Menjalankan#akun-demo)](Instalasi-dan-Menjalankan#akun-demo)).

## Format presentasi (11 slide)

1. Judul
2. Perkenalan (solo: profil singkat dan role sebagai analis, perancang, pengembang, penguji)
3. Latar belakang dan deskripsi
4. Batasan masalah
5. Pengenalan instansi (opsional; boleh diganti profil target pengguna)
6. Hasil analisis: flowmap, ERD, kamus data, DFD
7. Perancangan antarmuka
8. Jaringan semantik
9. Demo program
10. Kesimpulan
11. Penutup

## Checklist pengumpulan (hari UAS)

- [ ] Laporan akhir (5 bab: Pendahuluan, User Profile, Analisis Fungsional, Perancangan, Implementasi)
- [ ] Seluruh kode dan `dke.db`
- [ ] README instalasi
- [ ] Slide presentasi
- [ ] Video demo cadangan
- [ ] Akun demo siap

## Persiapan responsi

Siapkan jawaban untuk: mengapa memakai Flask Blueprint dan satu database bersama; bagaimana sesi dan Smart Landing bekerja; bagaimana Dark Mode disimpan; bagaimana checkout membuat enrollment; mengapa navigasi dibuat 3 level.

## Risiko dan mitigasi

| Risiko | Mitigasi |
|---|---|
| Lingkup terlalu besar untuk satu orang | Urutan pemotongan; kerjakan prioritas M dahulu |
| Tailwind CDN butuh internet saat demo | Siapkan hotspot; alternatif: hasilkan CSS statis dengan Tailwind CLI |
| Database rusak/hilang saat demo | Simpan salinan `dke.db`; jalankan ulang `seed.py` |
| Python/Flask dipertanyakan | Konfirmasi ke dosen sejak Fase 0 |
| Laporan baru ditulis di akhir | Tulis sambil jalan tiap akhir fase |
| Fitur terlihat "sederhana" di mata penguji | Pastikan data dinamis, validasi, alur multi-langkah, dan integrasi lintas modul terlihat saat demo |

## Batasan masalah

1. **Platform:** aplikasi web responsif; tidak ada aplikasi native.
2. **Skala:** tiap modul berskala MVP, fungsional, interaktif, punya lebih dari satu form.
3. **E-Commerce:** checkout simulasi (tanpa payment gateway, pengiriman, pembayaran nyata).
4. **Konten:** seed data terbatas (6 produk, 3 kursus, 5 tutorial, 10 artikel, 5 thread).
5. **Video:** tautan/embed atau berkas lokal ringan; tanpa unggah video oleh pengguna.
6. **Autentikasi:** email + kata sandi dengan sesi; tanpa OAuth dan verifikasi email.
7. **Forum:** moderasi minimal; tanpa chat real-time; notifikasi hanya in-app.
8. **Database:** SQLite satu berkas; bukan untuk beban tinggi.
9. **Bahasa antarmuka:** Indonesia.
10. **Pengujian:** Chrome, Edge, Firefox di desktop dan Android; aksesibilitas dasar, bukan sertifikasi WCAG penuh.
11. **Pengembang:** satu orang, selesai sebelum hari UAS.

## Hal yang perlu dikonfirmasi ke dosen

1. Pengerjaan **individu** diperbolehkan (PPT menyebut kelompok maksimal 3 orang).
2. **Python/Flask** diterima (PPT mencantumkan PHP, ASP, .NET, Java, HTML5).
3. Pendekatan analisis: struktural (DFD), UML, atau keduanya.
4. Tanggal UAS dan format pengumpulan.
5. User profile masih asumsi; validasi dengan 5-8 calon pengguna.

########## AKHIR: Roadmap-dan-Pengumpulan ##########

########## HALAMAN: _Sidebar ##########

**[[DKE Wiki](https://claude.ai/chat/Home)](Home)**

**Mulai**
- [[Instalasi dan Menjalankan](https://claude.ai/chat/Instalasi-dan-Menjalankan)](Instalasi-dan-Menjalankan)
- [[Arsitektur Sistem](https://claude.ai/chat/Arsitektur-Sistem)](Arsitektur-Sistem)
- [[Database](https://claude.ai/chat/Database)](Database)

**Modul**
- [[Information System](https://claude.ai/chat/Modul-Information-System)](Modul-Information-System)
- [[E-Commerce](https://claude.ai/chat/Modul-E-Commerce)](Modul-E-Commerce)
- [[E-Learning](https://claude.ai/chat/Modul-E-Learning)](Modul-E-Learning)
- [[E-Tutorial](https://claude.ai/chat/Modul-E-Tutorial)](Modul-E-Tutorial)
- [[Portal](https://claude.ai/chat/Modul-Portal)](Modul-Portal)
- [[Forum](https://claude.ai/chat/Modul-Forum)](Modul-Forum)

**Analisis dan Desain**
- [[Analisis Pengguna](https://claude.ai/chat/Analisis-Pengguna)](Analisis-Pengguna)
- [[Spesifikasi Fungsional](https://claude.ai/chat/Spesifikasi-Fungsional)](Spesifikasi-Fungsional)
- [[Perancangan Antarmuka](https://claude.ai/chat/Perancangan-Antarmuka)](Perancangan-Antarmuka)

**Proyek**
- [[Keamanan dan Pengujian](https://claude.ai/chat/Keamanan-dan-Pengujian)](Keamanan-dan-Pengujian)
- [[Roadmap dan Pengumpulan](https://claude.ai/chat/Roadmap-dan-Pengumpulan)](Roadmap-dan-Pengumpulan)

########## AKHIR: _Sidebar ##########

########## HALAMAN: _Footer ##########

Digital Knowledge Ecosystem · Tugas Besar IMK · Teknik Informatika, Universitas Bale Bandung

########## AKHIR: _Footer ##########