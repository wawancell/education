---
name: pembuat-soal-latihan
description: Workflow terstruktur untuk memetakan kisi-kisi ujian ke bab buku rujukan, menyusun kartu ringkasan materi bergamifikasi, dan menghasilkan aplikasi latihan soal interaktif berbasis single-page HTML & JavaScript (100% offline-first dengan sinkronisasi latar belakang Firebase REST API) lengkap dengan power-up baca rangkuman, sistem Hint (50:50 & intip kata), Soft Hearts, Combo Streak, Lencana, Misi Perbaikan, dan pembahasan lengkap. Gunakan skill ini setiap kali pengguna meminta pembuatan soal latihan, tryout, atau kuis interaktif dari kisi-kisi dan buku rujukan.
---

# Workflow Pembuatan Soal Latihan Interaktif Bergamifikasi (Single-Page HTML + JS)

Jalankan workflow ini secara berurutan untuk menghasilkan satu file HTML mandiri (*self-contained*, 100% *offline-first* tanpa library CDN eksternal, dengan dukungan sinkronisasi latar belakang ke Firebase Realtime Database REST API) yang siap dibuka langsung di browser maupun GitHub Pages.

## Fase 1: Klarifikasi Parameter & Pemetaan Kisi-Kisi
1. Pastikan 4 parameter teridentifikasi: **Jenjang & Kelas**, **Mata Pelajaran & Semester**, **Daftar Indikator Kisi-Kisi**, dan **Buku Rujukan** (Judul, Penulis, Penerbit, Kurikulum). Jika ada parameter krusial yang hilang, ajukan maksimal 2 pertanyaan singkat.
2. Petakan setiap indikator kisi-kisi ke Bab dan Subbab yang relevan pada buku rujukan, sekaligus rancang **Nama Misi Bertema** per Bab sesuai usia jenjang:
   - **SD (`tema_jenjang: "SD"`):** Tema petualangan ramah anak (contoh: `Bab 3` → `"🏝️ Pulau Kedamaian"`, `Bab 5` → `"👣 Jejak Dua Pemimpin"`).
   - **SMP/SMA (`tema_jenjang: "SMP"` / `"SMA"`):** Tema penguasaan akademik/strategis (contoh: `Bab 1` → `"🎯 Misi Konsep Dasar"`).
3. Tampilkan ringkasan tabel pemetaan kisi-kisi di chat sebelum atau bersamaan dengan pembuatan file HTML.

## Fase 2: Penyusunan Materi, Elemen Gamifikasi & Paket Soal (Struktur JSON `QUIZ_DATA`)
Susun konten menjadi struktur data `QUIZ_DATA` yang menghubungkan aktivitas membaca rangkuman langsung dengan kekuatan/bantuan (*power-up*) saat mengerjakan soal:

1. **Metadata & Konfigurasi Gamifikasi (`quiz_id`, `index_url`, `gamifikasi`):**
   - `quiz_id`: Path relatif kanonik file kuis yang **identik** dengan `QUIZ_CATALOG[].href` di `index.html` (contoh: `"kelas-6/latihan-pai-kelas6-sem1.html"`).
   - `index_url`: Path relatif menuju `index.html` di root workspace (contoh: `"../index.html"` untuk file di dalam subfolder `kelas-6/`).
   - `gamifikasi`:
     - `tema_jenjang`: `"SD"` | `"SMP"` | `"SMA"`.
     - `misi_bab`: Objek pemetaan kata kunci Bab ke label misi (contoh: `{ "Bab 3": "🏝️ Pulau Kedamaian" }`).
     - `pesan_motivasi`: Objek berisi kalimat penyemangat sesuai usia kelas (`sambutan`, array `benar`, `combo`, array `salah_ramah` yang hangat dan bebas rasa takut salah, serta `selesai`).
2. **Kartu Bekal Rangkuman (`sub_materi_kartu`) & Ringkasan (`materi`):**
   - Pecah ringkasan materi per subbab menjadi **kartu-kartu pendek (`sub_materi_kartu`)** berisi **maksimal 3–4 kalimat per kartu** agar ringan dan nyaman dibaca anak (khususnya jenjang SD).
   - Setiap objek kartu wajib memiliki: `id` (unik, mis. `"bab3-k1"`), `bab`, `nama_misi`, `judul_kartu`, `isi` (boleh memuat tag HTML inline `<strong>`, `<em>`), `xp_reward: 50`, dan `powerup_reward: "hint"`.
   - Sertakan pula array `materi` (`{ bab, poin: [...] }`) sebagai cadangan ringkasan terstruktur.
3. **Bagian A — Pilihan Ganda (`pilihan_ganda`, standar 15 soal):**
   - 4 opsi (`A–D`) untuk SD/SMP, 5 opsi (`A–E`) untuk SMA/SMK.
   - Campuran level kognitif: pemahaman (`C1–C2` ~40%), penerapan (`C3` ~40%), dan analisis kasus (`C4` ~20%).
   - Setiap soal **wajib** memiliki atribut: `no`, `indikator` (nomor kisi-kisi), `pertanyaan`, `opsi`, `jawaban`, `hint` (**1 kalimat petunjuk halus** yang mengarahkan penalaran tanpa membocorkan jawaban langsung, dipadukan dengan fitur **50:50** di UI), dan `pembahasan` lengkap.
4. **Bagian B — Isian Singkat (`isian`, standar 5 soal):**
   - Gunakan nama properti **`isian`**. Jawaban berupa kata kunci/istilah/angka spesifik (`kunci_utama`).
   - Sertakan array `kunci_alternatif` (variasi penulisan/sinonim/tanpa tanda diakritik yang sah, huruf kecil semua) untuk pencocokan otomatis.
   - Sertakan `hint` (1 kalimat petunjuk halus yang akan tampil bersama fitur **Intip Kata/Huruf Pertama** di UI) dan `pembahasan`.
5. **Bagian C — Uraian / Essay (`uraian`, standar 5 soal):**
   - Sertakan `no`, `indikator`, `pertanyaan`, `skor_maksimal` (standar `4`), `jawaban_ideal`, `hint` (panduan poin kunci yang perlu dijelaskan), `rubrik` (kriteria poin penilaian mandiri), dan `pembahasan` (isi selaras dengan `rubrik`).

## Fase 3: Perakitan Output Single-Page HTML + JavaScript & Pembaruan Daftar Isi
1. Baca file template di `assets/template-kuis.html`.
2. Buat atau perbarui file HTML latihan di folder jenjang/kelas yang sesuai di workspace pengguna dengan penamaan deskriptif (contoh: `kelas-6/latihan-pai-kelas6-sem1.html`).
3. Salin seluruh isi `assets/template-kuis.html` ke file tujuan, lalu ganti **hanya** blok di antara `// === MULAI QUIZ_DATA ===` dan `// === AKHIR QUIZ_DATA ===` (`const QUIZ_DATA = { ... };`) dengan data JSON lengkap hasil Fase 2. **Jangan menghapus** modul bawaan template (`SoundFX` Web Audio API, `StorageManager` multi-profil `localStorage`, `FirebaseAuthClient`, `FirebaseSyncManager`, timer baca 10 detik, Soft Hearts, Combo, Lencana, dan Misi Perbaikan).
4. **Pembaruan Wajib `index.html` (Daftar Isi & Dashboard Keluarga GitHub Pages):**
   - Setiap kali ada **penambahan latihan soal baru** maupun **perubahan/pembaruan latihan soal yang sudah ada** (judul, jumlah soal, topik, rujukan, atau nama/lokasi file), **selalu perbarui `index.html`** di root workspace.
   - Tambahkan atau sesuaikan entri pada array `const QUIZ_CATALOG = [ ... ];` (`kelas`, `semester`, `mapel`, `judul`, `href`, `rujukan`, `jumlah_soal`, `topik`) serta sinkronkan daftar cadangan di dalam blok `<noscript>`.
   - Pastikan `QUIZ_CATALOG[].href` menggunakan **path relatif** tanpa diawali `/` dan **sama persis** dengan nilai `QUIZ_DATA.quiz_id` pada file soal terkait agar pelacakan Skor Terbaik, Lencana, dan Sesi *Master Kisi-Kisi* di dashboard anak maupun Mode Pantau Orang Tua tersinkron akurat.
5. **Aturan Validasi Teknis:**
   - Pastikan seluruh indikator kisi-kisi terwakili secara merata pada soal.
   - Pastikan setiap kartu di `sub_materi_kartu` ringkas (maksimal 3–4 kalimat) dan setiap butir soal di `pilihan_ganda`, `isian`, dan `uraian` memiliki properti `hint` yang tidak membocorkan kunci jawaban secara langsung.
   - Pastikan tidak ada karakter kutip tidak ter-escape di dalam string JSON/JS yang dapat memicu *SyntaxError* JavaScript (uji dengan parser JS bila memungkinkan).
   - **Jangan gunakan library/script/font/audio CDN eksternal** (`<script src="...">` atau file `.mp3`) agar aplikasi 100% berjalan *offline-first* (sinkronisasi Firebase hanya berjalan di latar belakang melalui `fetch()` REST API bawaan browser saat perangkat terhubung ke internet).
   - Pastikan setiap `href` di `index.html` valid, relatif, dan merujuk ke file HTML yang benar-benar ada di workspace.
6. Setelah file latihan dan `index.html` selesai dibuat/diperbarui, sampaikan lokasi file, ringkasan pembaruan `index.html`, dan cara membukanya di browser kepada pengguna.
