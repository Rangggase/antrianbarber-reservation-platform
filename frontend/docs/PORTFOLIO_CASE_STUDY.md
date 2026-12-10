# Case Study — Antrian Barber

## Konteks dan masalah

Antrian Barber bermula dari proyek pemrograman web dasar di awal perkuliahan. Versi awal menampilkan informasi barbershop, tetapi belum memiliki navigasi antarhalaman yang terstruktur atau alur reservasi yang dapat dicoba. Saya menjadikannya proyek portofolio untuk mempraktikkan pengembangan antarmuka aplikasi yang lebih mudah dipahami dan diuji.

## Tujuan pengembangan

- Memperbarui desain menjadi konsisten dan responsif.
- Memisahkan halaman pelanggan melalui routing yang jelas.
- Membuat alur reservasi demo yang dapat digunakan tanpa backend.
- Mencatat hasil pengujian agar perubahan dapat diverifikasi.
- Menambahkan backend sungguhan: slot yang tidak bisa dobel, antrean yang dikelola staf, dan laporan sederhana untuk pemilik.

## Solusi yang dikembangkan

Website dibangun kembali dengan React, TypeScript, Vite, React Router, Tailwind CSS, dan komponen UI. Form reservasi diubah menjadi wizard tiga langkah. Pengguna dapat memilih layanan dan barber ilustratif, menentukan jadwal preferensi, lalu memperoleh tiket demo yang tersimpan di browser sendiri.

Tahap berikutnya menambahkan backend FastAPI + PostgreSQL. Pelanggan dapat memesan slot yang benar-benar kosong dan memeriksa nomor antrean serta perkiraan waktu tunggu. Admin dan barber masuk ke area staf untuk mengonfirmasi booking, menjalankan antrean harian, melihat laporan (pendapatan, tingkat tidak hadir, jam tersibuk), dan mengatur jam kerja serta cuti barber. Frontend tetap bisa berjalan mandiri dalam mode demo; mode API dipilih saat build. Gambaran sistem ada di [docs/ARCHITECTURE.md](../../docs/ARCHITECTURE.md) dan skema database di [docs/DATABASE.md](../../docs/DATABASE.md).

## Keputusan teknis

- **Routing terpisah:** memudahkan navigasi dan pemeliharaan halaman.
- **Komponen reusable:** topbar, footer, katalog, dan formulir dipisah sesuai tanggung jawab.
- **Data simulasi:** mendukung prototipe sebelum API tersedia, dengan batasan data lokal dinyatakan jelas.
- **Pengujian Playwright:** memeriksa alur kritis termasuk kasus negatif.
- **Lighthouse:** mengevaluasi performa dan aspek kualitas lainnya pada hasil build production lokal.
- **Aturan penting dijaga database:** tidak ada dua booking aktif yang bertabrakan pada satu barber (exclusion constraint) dan satu pelanggan hanya punya satu tiket aktif per hari WIB (indeks unik parsial). Kode aplikasi tetap mengecek lebih dulu agar pesan error ramah, tetapi database menjadi penjaga terakhir.
- **Tiket tanpa akun pelanggan:** akses ke tiket memakai token HMAC, sehingga kode tiket saja tidak membuka data apa pun, dan respons publik tidak pernah memuat nama atau nomor HP.
- **Area staf terpisah dari pelanggan:** peran `admin` dan `barber`, JWT berumur pendek dengan secret terpisah, password di-hash dengan scrypt, dan akun dimuat ulang di setiap request sehingga menonaktifkan akun langsung berlaku.
- **Alur status yang eksplisit:** `pending → confirmed → in_service → completed`, plus `cancelled` dan `no_show`; nomor antrean diberikan saat konfirmasi, berurutan per barber per hari WIB.

## Hasil terukur

- 10/10 pengujian manual yang dilakukan pengembang lulus.
- Lighthouse Beranda (median 3 kali jalan, setelah redesain Karcis): Desktop 100 Performance, 100 Accessibility, 100 Best Practices, 92 SEO; Mobile 95 / 100 / 100 / 92. Performance mobile semula 80 (LCP 4,7 detik) karena foto hero dimuat dari host eksternal; setelah foto dijadikan webp lokal (50–89 KB, dari 478 KB) LCP turun menjadi sekitar 2,6 detik.
- Lighthouse Reservasi: Desktop 100 / 100 / 100 / 91; Mobile 97 / 100 / 100 / 91.

Pengukuran memakai Lighthouse 12.6.1 pada build produksi lokal (`vite preview`), 15 November 2026. Angka rilis v2.1e sebelumnya (Beranda 100/95/100/92, Reservasi 99/96/100/91) tidak dibandingkan langsung karena mode perangkatnya tidak pernah dipastikan. Untuk backend dan area staf (diukur pada mesin pengembang; tes backend juga berjalan di GitHub Actions):

- 118 tes backend lulus: 104 pada SQLite dan 14 pada PostgreSQL asli (constraint, migrasi bolak-balik, balapan konkurensi).
- 63 tes Playwright lulus: 29 baseline demo (termasuk shell pelanggan), 14 area staf, 3 build produksi memakai API, 5 dengan API di-mock, dan 12 untuk sistem desain.

Sprint 5 (sistem desain) mengganti tampilan pelanggan dan area staf dengan token dan komponen baru. Pengukuran sesudahnya ada di `design-system/audit/after/metrics.txt`: di 8 rute pelanggan pada lebar 320 sampai 1440px, judul tunggal, tanpa overflow horizontal, dan tanpa teks di bawah 13px. Di layar ponsel dan tablet tidak ada kontrol di bawah 44px; di desktop tersisa satu tombol header 40px yang memang diizinkan untuk pointer halus. Uji aksesibilitas otomatis (axe) sudah terpasang: tujuh rute pelanggan lulus untuk pelanggaran serius dan kritis. Lighthouse sudah diukur ulang (lihat di atas). Belum dilakukan: pemeriksaan pelanggaran axe tingkat sedang dan ringan.

Hasil tersebut tidak menyatakan sudah ada pelanggan nyata atau reservasi produksi. Skor Lighthouse adalah estimasi laboratorium di mesin pengembang.

## Pelajaran yang diperoleh

Proyek ini menunjukkan bahwa perbaikan tampilan perlu diikuti validasi alur. Pengujian otomatis sebelumnya sempat menemukan masalah pada navigasi mobile dan alur booking yang belum tampak pada pengujian manual. Perbaikan tersebut menjadi alasan pentingnya regresi dan pencatatan bukti sebelum release.

Tahap backend menambah tiga pelajaran lain:

- **Tes konkurensi menemukan bug yang tidak terlihat pada satu permintaan.** Saat enam konfirmasi dikirim bersamaan, nomor antrean tidak pernah ganda (indeks unik bekerja), tetapi sekitar separuh percobaan membuat satu permintaan sah gagal karena kalah berulang. Perbaikannya adalah mengunci baris barber selama pemberian nomor.
- **Menguji dengan menghancurkan.** Untuk memastikan sebuah tes bermakna, kode yang dilindunginya saya matikan sementara dan tes harus gagal. Cara ini juga mengoreksi penilaian saya sendiri: aturan satu tiket per pelanggan per hari ternyata sudah aman dari balapan berkat kunci baris pelanggan, dan indeks unik berfungsi sebagai pertahanan berlapis, bukan perbaikan atas bug.
- **Mock tidak membuktikan integrasi.** Tes browser dengan API palsu menulis header CORS sendiri, sehingga tidak akan menangkap header yang lupa diizinkan. Kecocokan CORS yang sebenarnya dibuktikan terpisah lewat tes preflight di backend dan server yang dijalankan sungguhan.

## Tahap lanjutan

Frontend sudah di-deploy sebagai [demo publik](https://antrianbarber-reservation-platform.vercel.app). Belum dikerjakan: hosting backend, notifikasi ke pelanggan, penguncian akun setelah banyak percobaan login, rate limiter bersama untuk banyak proses, dan kebijakan retensi data pribadi. Daftar batasan yang diketahui ada di [docs/ARCHITECTURE.md](../../docs/ARCHITECTURE.md).
