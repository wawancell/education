---
name: pembuat-soal-latihan
description: Workflow terstruktur untuk memetakan kisi-kisi ujian ke bab buku rujukan, menyusun ringkasan materi, dan menghasilkan aplikasi latihan soal interaktif berbasis single-page HTML & JavaScript lengkap dengan fitur periksa jawaban otomatis, perhitungan skor, dan pembahasan seluruh soal. Gunakan skill ini setiap kali pengguna meminta pembuatan soal latihan, tryout, atau kuis interaktif dari kisi-kisi dan buku rujukan.
---

# Workflow Pembuatan Soal Latihan Interaktif (Single-Page HTML + JS)

Jalankan workflow ini secara berurutan untuk menghasilkan satu file HTML mandiri (*self-contained*, tanpa dependensi eksternal) yang siap dibuka langsung di browser.

## Fase 1: Klarifikasi Parameter & Pemetaan Kisi-Kisi
1. Pastikan 4 parameter teridentifikasi: **Jenjang & Kelas**, **Mata Pelajaran & Semester**, **Daftar Indikator Kisi-Kisi**, dan **Buku Rujukan** (Judul, Penulis, Penerbit, Kurikulum). Jika ada parameter krusial yang hilang, ajukan maksimal 2 pertanyaan singkat.
2. Petakan setiap indikator kisi-kisi ke Bab dan Subbab yang relevan pada buku rujukan.
3. Tampilkan ringkasan tabel pemetaan kisi-kisi di chat sebelum atau bersamaan dengan pembuatan file HTML.

## Fase 2: Penyusunan Materi & Paket Soal (Struktur JSON)
Susun konten menjadi struktur data JSON yang meliputi:
1. **Ringkasan Materi per Bab:** Poin-poin inti, definisi, rumus/dalil, dan tabel hafalan cepat sebagai bahan belajar sebelum mengerjakan soal.
2. **Bagian A — Pilihan Ganda (standar 15 soal):**
   - 4 opsi (`A–D`) untuk SD/SMP, 5 opsi (`A–E`) untuk SMA/SMK.
   - Campuran level kognitif: pemahaman (`C1–C2` ~40%), penerapan (`C3` ~40%), dan analisis kasus (`C4` ~20%).
   - Setiap soal wajib memiliki atribut `indikator` (nomor kisi-kisi) dan `pembahasan` lengkap.
3. **Bagian B — Isian Singkat (standar 5 soal):**
   - Jawaban berupa kata kunci/istilah/angka spesifik.
   - Sertakan array `kunci_alternatif` (variasi penulisan/sinonim yang sah, huruf kecil semua) untuk pencocokan otomatis.
4. **Bagian C — Uraian / Essay (standar 5 soal):**
   - Sertakan `jawaban_ideal`, `rubrik` (poin penilaian), dan `skor_maksimal` untuk fitur penilaian mandiri (*self-assessment*) di halaman HTML.

## Fase 3: Perakitan Output Single-Page HTML + JavaScript & Pembaruan Daftar Isi
1. Baca file template di `assets/template-kuis.html`.
2. Buat atau perbarui file HTML latihan di folder jenjang/kelas yang sesuai di workspace pengguna dengan penamaan deskriptif (contoh: `kelas-6/latihan-pai-kelas6-sem1.html`).
3. Salin seluruh isi `assets/template-kuis.html` ke file tujuan, lalu ganti blok `const QUIZ_DATA = { ... };` dengan data JSON lengkap hasil Fase 2. Pastikan properti `index_url` diisi path relatif menuju `index.html` (misalnya `"../index.html"` untuk file di dalam subfolder `kelas-6/` atau `"index.html"` jika di root) agar tombol navigasi kembali ke daftar isi selalu akurat.
4. **Pembaruan Wajib `index.html` (Daftar Isi GitHub Pages):**
   - Setiap kali ada **penambahan latihan soal baru** maupun **perubahan/pembaruan latihan soal yang sudah ada** (judul, jumlah soal, topik, rujukan, atau nama/lokasi file), **selalu perbarui `index.html`** di root workspace.
   - Tambahkan atau sesuaikan entri pada array `const QUIZ_CATALOG = [ ... ];` (`kelas`, `semester`, `mapel`, `judul`, `href`, `rujukan`, `jumlah_soal`, `topik`) serta sinkronkan daftar cadangan di dalam blok `<noscript>`.
   - Gunakan **path relatif** pada `href` tanpa diawali `/` (contoh: `kelas-6/latihan-pai-kelas6-sem1.html`) agar tetap berfungsi baik secara lokal maupun saat dipublikasikan melalui GitHub Pages.
5. **Aturan Validasi Teknis:**
   - Pastikan seluruh indikator kisi-kisi terwakili secara merata pada soal.
   - Pastikan tidak ada karakter kutip tidak ter-escape di dalam string JSON yang dapat memicu *SyntaxError* JavaScript.
   - Jangan gunakan library CDN eksternal agar file dapat dijalankan 100% offline.
   - Pastikan setiap `href` di `index.html` valid, relatif, dan merujuk ke file HTML yang benar-benar ada di workspace.
6. Setelah file latihan dan `index.html` selesai dibuat/diperbarui, sampaikan lokasi file, ringkasan pembaruan `index.html`, dan cara membukanya di browser kepada pengguna.