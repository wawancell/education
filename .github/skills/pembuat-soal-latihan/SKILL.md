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

## Fase 3: Perakitan Output Single-Page HTML + JavaScript
1. Baca file template di `assets/template-kuis.html`.
2. Buat file HTML baru di workspace pengguna dengan penamaan deskriptif (contoh: `latihan-pai-kelas6-bab3-5.html`).
3. Salin seluruh isi `assets/template-kuis.html` ke file tujuan, lalu ganti blok `const QUIZ_DATA = { ... };` dengan data JSON lengkap hasil Fase 2.
4. **Aturan Validasi Teknis:**
   - Pastikan seluruh indikator kisi-kisi terwakili secara merata pada soal.
   - Pastikan tidak ada karakter kutip tidak ter-escape di dalam string JSON yang dapat memicu *SyntaxError* JavaScript.
   - Jangan gunakan library CDN eksternal agar file dapat dijalankan 100% offline.
5. Setelah file selesai dibuat, sampaikan lokasi file dan cara membukanya di browser kepada pengguna.