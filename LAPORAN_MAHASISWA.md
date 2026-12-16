# Laporan Praktik Keamanan — Pertemuan 12

Nama: Agung Dwi Pradipta dan Akbar Maulana Dewson
NIM: 12523035 dan 12523002
Repository GitHub: https://github.com/agungdwipradiptaa22/security_lab.git

## 1. Dependency audit
Perintah yang dijalankan: `bun install`, `bun audit`
Hasil asli (temuan / tidak ada temuan / gagal mengakses registry): `bun install` (`bun v1.4.4`) menghasilkan `No packages! Deleted empty lockfile`. `bun audit` gagal dengan pesan `error: missing lockfile, nothing to audit` (`note: run 'bun install' first`).
Analisis: Pada `package.json` tidak terdapat `dependencies` maupun `devDependencies` karena proyek hanya memakai API bawaan Bun. Akibatnya `bun.lock` tidak terbentuk dan `bun audit` tidak memiliki daftar package eksternal untuk diperiksa. Berdasarkan latihan tabel pada `simulasi/CONTOH_LAPORAN_AUDIT.md`, jika ditemukan severity `High` (contoh fiktif `sample-parser` `1.0.0`), tindakan yang dipertimbangkan adalah memeriksa advisory, melakukan pembaruan aman (menghindari pembaruan mayor sembarangan), lalu menguji ulang; sedangkan untuk severity `Moderate` (contoh fiktif `sample-helper` `2.1.0`), perlu ditinjau apakah package tersebut benar-benar dipakai dan bagaimana dampaknya terhadap aplikasi.
Tindakan: Proyek dibiarkan tanpa package eksternal sesuai kondisi awal dan hasil dicatat apa adanya.
Bukti pemeriksaan ulang: Tidak ada perubahan pada `package.json` (`bun install` tetap melaporkan `No packages! Deleted empty lockfile`, `bun audit` tetap `error: missing lockfile, nothing to audit`).

## 2. Konfigurasi rahasia
Temuan:
1. `compose.yaml` sudah memakai interpolasi environment variable (`${MYSQL_PASSWORD:?Set MYSQL_PASSWORD}`, dll.), tidak ada kredensial yang di-hardcode.
2. `.gitignore` sudah mengabaikan `.env` dan `.env.*` serta tetap mengizinkan `!.env.example`.
3. `.env.example` sebelumnya berisi nilai contoh yang sama persis dengan `.env` (`MYSQL_PASSWORD=latihan_lokal_saja`, `MYSQL_ROOT_PASSWORD=contoh_root_lokal`).
4. `config/demo-credentials.txt` berisi token dan password dummy (`DEMO_API_TOKEN`, `DEMO_PASSWORD`) dalam file teks biasa di repository. Pola ini tidak boleh dipakai untuk kredensial sungguhan karena file yang di-commit ke Git dapat dibaca oleh siapa pun yang mengakses repository dan tetap tersimpan di riwayat commit meskipun file dihapus di commit berikutnya.
Bukti:
- `config/demo-credentials.txt` baris 3-4 memuat `DEMO_API_TOKEN=DEMO_ONLY_NOT_A_REAL_TOKEN_123` dan `DEMO_PASSWORD=DEMO_ONLY_DO_NOT_USE`.
- `.env.example` sebelumnya memuat nilai password yang identik dengan `.env`.
Perbaikan:
- Mengganti `MYSQL_PASSWORD` dan `MYSQL_ROOT_PASSWORD` pada `.env.example` menjadi placeholder (`CHANGE_ME_APP_PASSWORD` dan `CHANGE_ME_ROOT_PASSWORD`) agar template terpisah jelas dari nilai privat di `.env`.
- Menginisialisasi repository Git (`git init`) dan memastikan rahasia tetap hanya berada di `.env` yang diabaikan Git.
Verifikasi Git:
- `git check-ignore -v .env` menghasilkan `.gitignore:1:.env	.env`.
- `git status -s` menampilkan `.env.example`, `.gitignore`, dan file proyek lainnya, sedangkan `.env` tidak muncul (tidak ikut di-track/commit).

## 3. Validasi dan tampilan web
Hasil `bun test` sebelum: `2 pass`, `8 fail` (`10 expect() calls`). Yang gagal: `nama dengan spasi luar dinormalisasi`, `nama kosong ditolak`, `nama di atas 60 karakter ditolak`, `harga negatif ditolak`, `harga pecahan ditolak`, `harga nol ditolak`, `harga NaN ditolak`, dan `harga lebih dari satu miliar ditolak`.
Masalah yang ditemukan:
1. `validateProductName` di `src/validation.ts` belum melakukan `.trim()`, belum menolak string kosong, dan belum membatasi panjang maksimal 60 karakter.
2. `validatePrice` di `src/validation.ts` belum memeriksa bilangan bulat (`Number.isInteger`), sehingga `NaN`, angka pecahan, nol, negatif, maupun nilai di atas `1_000_000_000` lolos.
3. `public/index.html` menggunakan `li.innerHTML = ...` untuk menampilkan `product.name` dan `product.price` dari server/input pengguna, sehingga berisiko Cross-Site Scripting (XSS) bila nama produk mengandung tag HTML/script.
Perubahan yang dibuat:
- Memperbaiki `validateProductName` di `src/validation.ts` untuk melakukan `.trim()` lalu menolak string dengan panjang `0` atau `> 60`.
- Memperbaiki `validatePrice` di `src/validation.ts` agar hanya menerima bilangan bulat (`Number.isInteger`) dengan rentang `1` sampai `1_000_000_000`.
- Mengubah `li.innerHTML` menjadi `li.textContent` di `public/index.html` agar teks dari pengguna dirender sebagai teks biasa, bukan HTML yang dieksekusi browser.
Hasil `bun test` setelah: `10 pass`, `0 fail` (`10 expect() calls` di `tests/validation.test.ts`).
Penjelasan keamanan query database: Query di `src/index.ts` menggunakan *parameterized query* melalui tagged template `db\`INSERT INTO products (name, price) VALUES (${name}, ${price})\``. Pendekatan ini lebih aman daripada merangkai string SQL secara manual karena nilai input dikirim terpisah sebagai parameter data, bukan digabungkan menjadi bagian dari perintah SQL, sehingga karakter khusus SQL di dalam input tidak dapat mengubah struktur query (mencegah SQL Injection).

## 4. GitHub Actions
URL workflow run: https://github.com/agungdwipradiptaa22/security_lab/actions (ganti dengan URL spesifik run dari tab Actions)
Status dan langkah yang diperiksa: Workflow `.github/workflows/security.yml` terpicu saat `push` ke branch `main`. Langkah `bun install` dan `bun test` berjalan, namun langkah `Audit dependency` (`bun audit` v1.4.5) gagal dengan exit code `1` (`error: missing lockfile, nothing to audit`).
Bukti perbaikan jika pernah gagal: Kegagalan pada langkah `Audit dependency` terjadi bukan karena adanya kerentanan package atau kesalahan jaringan, melainkan karena `package.json` tidak memiliki dependency eksternal sehingga `bun install` tidak menghasilkan `bun.lock`. Kondisi ini dicatat apa adanya sebagai pemeriksaan audit yang tidak dapat dilakukan karena tidak ada lockfile/package, bukan sebagai bukti bahwa proyek bebas kerentanan.

## 5. Penggunaan bantuan AI (jika ada)
Alat:
Pertanyaan/perintah yang diberikan:
Bagian yang digunakan:
Cara saya memverifikasi:

## Kesimpulan
Apa batasan audit dependency dan pengujian otomatis?
Audit dependency hanya memeriksa kerentanan yang sudah diketahui pada package pihak ketiga yang tercatat di lockfile, sehingga tidak dapat mendeteksi bug logika, kesalahan konfigurasi rahasia, atau kerentanan pada kode buatan sendiri (dan tidak berjalan jika tidak ada lockfile). Pengujian otomatis (`bun test`) maupun pipeline CI yang hijau juga hanya memverifikasi skenario yang tertulis di dalam test case; keduanya tidak menggantikan peninjauan kode secara manual, pemeriksaan keamanan tampilan (seperti XSS), maupun pengelolaan konfigurasi rahasia.
