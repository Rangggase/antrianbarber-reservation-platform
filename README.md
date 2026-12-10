<div align="center">

# ✂️ Antrian Barber

**Platform reservasi dan antrean barbershop fullstack: pelanggan memesan slot dan menerima karcis, staf menjalankan antrean, pemilik membaca laporan.**

[![CI](https://github.com/Rangggase/antrianbarber-reservation-platform/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Rangggase/antrianbarber-reservation-platform/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

### [🚀 Coba demo langsung](https://antrianbarber-reservation-platform.vercel.app)

[Fitur](#-fitur) · [Tampilan](#-tampilan) · [Arsitektur](#-arsitektur) · [Menjalankan lokal](#-menjalankan-secara-lokal) · [Dokumentasi](#-dokumentasi)

<img src="docs/screenshots/home.webp" alt="Beranda Antrian Barber" width="900">

</div>

> **Tentang demo online:** berjalan dalam *mode demo*, jadi reservasi hanya tersimpan di browser Anda dan tidak perlu akun. Area staf dan laporan membutuhkan backend, yang bisa [dijalankan secara lokal](#-menjalankan-secara-lokal).

## 💡 Latar belakang

Barbershop kecil sering mengatur antrean lewat chat atau catatan manual: slot bisa dobel, pelanggan tidak tahu kapan gilirannya, dan pemilik tidak punya gambaran pendapatan atau tingkat tidak hadir.

Antrian Barber menjawabnya dengan konsep **"Karcis"**: setiap booking menjadi tiket yang bisa diperiksa pelanggan dan dijalankan staf di hari kedatangan. Proyek ini berawal dari tugas Pemrograman Web, lalu dikembangkan menjadi proyek portofolio Sistem Informasi.

## ✨ Fitur

| Peran | Yang bisa dilakukan |
| --- | --- |
| 🧑 **Pelanggan** | Memilih layanan, barber, dan slot kosong dalam tiga langkah · menerima karcis tanpa membuat akun · melihat nomor antrean dan perkiraan waktu tunggu · membatalkan tiket |
| 💈 **Barber** | Melihat antrean harian miliknya · mengonfirmasi booking · menjalankan status `pending → confirmed → in_service → completed`, plus `cancelled` dan `no_show` |
| 📊 **Admin** | Semua antrean · laporan pendapatan, tingkat tidak hadir, dan jam tersibuk · mengatur jam kerja dan cuti barber |

## 📸 Tampilan

### Pelanggan

| Pilih waktu | Karcis terbit |
| :---: | :---: |
| <img src="docs/screenshots/booking.webp" alt="Langkah memilih hari dan jam dengan pratinjau karcis" width="430"> | <img src="docs/screenshots/ticket.webp" alt="Karcis reservasi demo yang sudah terbit" width="430"> |

### Area staf

| Antrean harian | Laporan |
| :---: | :---: |
| <img src="docs/screenshots/staff-dashboard.webp" alt="Dasbor antrean harian staf" width="430"> | <img src="docs/screenshots/staff-reports.webp" alt="Laporan pendapatan dan tingkat tidak hadir" width="430"> |

### Ponsel

<div align="center">
<img src="docs/screenshots/mobile-home.webp" alt="Beranda di ponsel" width="240">&nbsp;&nbsp;
<img src="docs/screenshots/mobile-booking.webp" alt="Reservasi di ponsel" width="240">&nbsp;&nbsp;
<img src="docs/screenshots/mobile-barber.webp" alt="Profil barber di ponsel" width="240">
</div>

*Semua nama, nomor telepon, harga, dan jadwal pada gambar adalah data fiktif.*

## 🏗 Arsitektur

```mermaid
flowchart LR
    subgraph Browser["Frontend · React + TypeScript"]
        C["Halaman pelanggan"]
        S["Area staf"]
    end
    subgraph API["Backend · FastAPI"]
        R["Router /api/v1"] --> SV["Service layer<br/>aturan bisnis"]
    end
    DB[("PostgreSQL<br/>constraint penjaga jadwal")]

    C -- "token tiket HMAC" --> R
    S -- "JWT staf" --> R
    SV --> DB
    C -. "mode demo" .-> LS[("localStorage")]
```

Diagram lengkap beserta alur booking dan konfirmasi ada di [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md); skema database di [docs/DATABASE.md](docs/DATABASE.md).

## 🧠 Tantangan teknis yang diselesaikan

- **Jadwal tidak bisa bentrok.** Exclusion constraint PostgreSQL menolak dua booking aktif yang waktunya bertumpang tindih pada satu barber, termasuk saat dua permintaan datang bersamaan.
- **Nomor antrean aman dari balapan.** Tes konkurensi menemukan bahwa konfirmasi serentak bisa saling kalah dan gagal; perbaikannya mengunci baris barber selama pemberian nomor, dengan indeks unik sebagai pertahanan kedua.
- **Tiket tanpa akun, tanpa bocor data.** Akses tiket memakai token HMAC, dan API publik tidak pernah mengembalikan nama atau nomor HP.
- **Autentikasi staf.** Password di-hash dengan scrypt, JWT dengan secret terpisah, dan akun dimuat ulang tiap request sehingga menonaktifkan akun langsung berlaku.
- **Error dan log yang bisa ditelusuri.** Format seragam `{detail, code, request_id}`; log tidak memuat data pribadi maupun token.
- **Sistem desain berbasis token.** Satu sumber warna, kontrasnya diperiksa otomatis terhadap batas WCAG.

## 🛠 Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, React Router, Tailwind CSS 4 |
| Backend | FastAPI, SQLAlchemy, Alembic |
| Database | PostgreSQL (SQLite hanya untuk tes cepat) |
| Pengujian | pytest, Playwright, axe-core, Lighthouse |
| CI / Hosting | GitHub Actions, Vercel (frontend) |

## ✅ Kualitas

| Aspek | Hasil |
| --- | --- |
| Tes backend | **118 tes**: 104 pada SQLite dan 14 pada PostgreSQL asli (constraint, migrasi bolak-balik, konkurensi). Dijalankan di CI |
| Tes end-to-end | **63 tes Playwright**: alur pelanggan, area staf, build produksi mode API, sistem desain |
| Aksesibilitas | axe-core (WCAG 2A/2AA) pada 7 rute pelanggan tanpa pelanggaran serius atau kritis |
| Kontras warna | 32 dari 32 pasangan token lulus batas WCAG |
| Lighthouse | Performance **95–100** · Accessibility **100** · Best Practices **100** · SEO **91–92** |

<sub>Playwright, axe, dan Lighthouse diukur di mesin pengembang pada 15 November 2026. Lighthouse memakai build produksi lokal (Beranda dan Reservasi, Mobile dan Desktop, median 3 kali jalan). Rincian dan batasannya ada di <a href="frontend/docs/qa/TEST_REPORT.md">laporan QA</a>.</sub>

## 🚀 Menjalankan secara lokal

Butuh Node.js 24 dan, untuk backend, Python 3.11+ serta PostgreSQL.

```bash
git clone https://github.com/Rangggase/antrianbarber-reservation-platform.git
cd antrianbarber-reservation-platform
```

### Frontend saja (mode demo)

```bash
cd frontend
npm ci
npm run dev          # http://localhost:5173
```

<details>
<summary><b>Fullstack: frontend + API + PostgreSQL</b> (termasuk area staf)</summary>

<br>

**1. Backend** (PowerShell; buat dulu database `antrian_barber_db`)

```powershell
cd backend
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
Copy-Item .env.example .env
```

Isi `DB_PASSWORD`, `BOOKING_TOKEN_SECRET`, dan `STAFF_JWT_SECRET` di `.env`, lalu:

```powershell
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m scripts.seed_demo
.\.venv\Scripts\python.exe -m scripts.seed_schedules_demo
.\.venv\Scripts\python.exe -m scripts.create_staff --username admin --full-name "Admin" --role admin
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

**2. Frontend** (terminal kedua)

```powershell
cd frontend
Copy-Item .env.example .env.development.local
```

Ubah `VITE_DATA_SOURCE=api` di berkas tersebut, lalu jalankan `npm ci` dan `npm run dev`. Login staf ada di `http://localhost:5173/staff/login`, dokumentasi API interaktif di `http://127.0.0.1:8000/docs`.

Panduan lengkap: [backend/README_SETUP.md](backend/README_SETUP.md).

</details>

<details>
<summary><b>Menjalankan tes</b></summary>

<br>

```bash
# dari backend/
python -m pytest -q

# dari frontend/
npx playwright install chromium
npx playwright test --project=chromium --workers=1
npm run e2e:staff
npm run e2e:ui
npm run check:contrast
```

</details>

## 📁 Struktur proyek

```
.
├── frontend/        React + TypeScript + Vite (UI pelanggan, area staf, tes Playwright)
├── backend/         FastAPI + SQLAlchemy + Alembic (API, keamanan, tes pytest)
├── design-system/   Rencana sistem desain "Karcis" dan bukti sebelum/sesudah
└── docs/            Arsitektur, database, screenshot
```

## 📚 Dokumentasi

| Dokumen | Isi |
| --- | --- |
| [Arsitektur](docs/ARCHITECTURE.md) | Diagram komponen, alur booking, keputusan desain, batasan yang diketahui |
| [Database](docs/DATABASE.md) | ERD, constraint PostgreSQL, alur status, zona waktu |
| [Studi kasus](frontend/docs/PORTFOLIO_CASE_STUDY.md) | Konteks, keputusan teknis, hasil terukur, pelajaran |
| [Laporan QA](frontend/docs/qa/TEST_REPORT.md) | Cakupan pengujian dan batasannya |
| [Sistem desain](design-system/MASTER.md) | Token, komponen, rencana implementasi |
| [Roadmap](frontend/docs/ROADMAP.md) | Riwayat versi dan rencana |

## 🔒 Privasi dan data

Ini demo portofolio, bukan layanan barbershop sungguhan: **gunakan nama dan nomor HP fiktif.** Pada mode API, nama dan nomor HP disimpan apa adanya di database agar staf dapat menghubungi pelanggan, dan belum ada penghapusan otomatis. Pada mode demo, data hanya ada di browser Anda.

---

<div align="center">

Dibuat oleh [**@Rangggase**](https://github.com/Rangggase) · Mahasiswa Sistem Informasi

</div>
