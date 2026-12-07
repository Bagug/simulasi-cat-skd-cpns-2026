# Product Requirements Document (PRD)
**Nama Produk:** Simulasi CAT BKN – Seleksi Kompetensi Dasar (SKD) CPNS 2026  
**Referensi Regulasi:** KepmenPANRB Nomor 674 Tahun 2026 tentang Nilai Ambang Batas SKD Pengadaan Pegawai Negeri Sipil Tahun Anggaran 2026  
**Versi:** 2.0 (Multi-Mode + Figural Engine)

---

## 1. Latar Belakang & Tujuan
Aplikasi ini dirancang sebagai simulator ujian berbasis *Computer Assisted Test* (CAT) BKN yang menyerupai antarmuka dan mekanisme ujian resmi CPNS 2026. Sistem menyediakan fleksibilitas bagi peserta untuk berlatih baik dalam mode kilat (Mini), mode ujian penuh 110 soal berwaktu, maupun mode latihan santai tanpa tekanan batas waktu.

---

## 2. Mode Ujian (3 Mode Utama)

| No | Mode Ujian | Komposisi Soal | Durasi | Nilai Ambang Batas (Passing Grade) |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Simulasi Mini (Dengan Waktu)** | **22 Soal** (6 TWK, 7 TIU, 9 TKP) | 20 Menit (Countdown + Auto-Submit) | TWK ≥ 15/30, TIU ≥ 16/35, TKP ≥ 34/45 |
| **2** | **Simulasi Standar CAT BKN (Full)** | **110 Soal** (30 TWK, 35 TIU, 45 TKP) | 100 Menit (Countdown + Auto-Submit) | **TWK ≥ 65/150, TIU ≥ 80/175, TKP ≥ 166/225** |
| **3** | **Mode Latihan Santai (Tanpa Waktu)** | Pilihan: **22 Soal** atau **110 Soal** | Tanpa Batas Waktu (Elapsed Timer) | Mengikuti standar paket yang dipilih |

---

## 3. Kisi-Kisi & Aturan Skoring (KepmenPANRB No. 674 Tahun 2026)

### A. Tes Wawasan Kebangsaan (TWK)
* **Kisi-Kisi:** Nasionalisme, Integritas, Bela Negara, Pilar Negara (Pancasila, UUD 1945, NKRI, Bhinneka Tunggal Ika), dan Bahasa Negara.
* **Skoring:** Benar = **+5**, Salah = **0**, Tidak Menjawab = **0**.

### B. Tes Intelegensia Umum (TIU)
* **Kisi-Kisi:**
  1. *Kemampuan Verbal:* Analogi, Silogisme, Penalaran Analitis.
  2. *Kemampuan Numerik:* Berhitung, Deret Angka, Perbandingan Kuantitatif, Soal Cerita.
  3. *Kemampuan Figural (SVG Interaktif):* Analogi Gambar, Ketidaksamaan/Serial Gambar, dan Penalaran Matriks 3×3.
* **Skoring:** Benar = **+5**, Salah = **0**, Tidak Menjawab = **0**.

### C. Tes Karakteristik Pribadi (TKP)
* **Kisi-Kisi:** Pelayanan Publik, Jejaring Kerja, Sosial Budaya, Teknologi Informasi dan Komunikasi (TIK), Profesionalisme, dan Anti Radikalisme.
* **Skoring:** Setiap opsi jawaban (A–E) memiliki bobot nilai **1, 2, 3, 4, atau 5**. Tidak menjawab = **0**.

---

## 4. Spesifikasi Antarmuka & Fitur Utama
1. **Layar Beranda & Kisi-Kisi:** Pemilihan 3 mode ujian, kartu informasi ambang batas resmi, serta tombol lihat kisi-kisi materi.
2. **Antarmuka Ujian CAT BKN:**
   * Header informasi peserta, mode ujian, kategori subtes aktif, dan timer digital (berubah merah berkedip saat sisa waktu < 5 menit pada mode berwaktu).
   * Area soal dengan dukungan rendering **SVG vektor** pada soal dan opsi jawaban Figural.
   * Tombol aksi: **Simpan & Lanjutkan**, **Ragu-Ragu** (indikator kuning), dan **Lewati**.
   * Panel navigasi nomor soal (1–22 atau 1–110) dengan filter per subtes (`Semua`, `TWK`, `TIU`, `TKP`) dan legenda status warna.
3. **Layar Hasil & Pembahasan:**
   * Banner status kelulusan (**LULUS PASSING GRADE** hanya jika ketiga subtes memenuhi/melampaui nilai ambang batas).
   * Rincian skor per subtes dengan *progress bar* dan penanda batas lulus.
   * Mode Pembahasan Lengkap dengan filter (`Semua`, `Salah/Belum Optimal`, `Ragu-Ragu`, `TWK`, `TIU`, `TKP`) yang menampilkan kunci jawaban, rasionalisasi, dan rincian bobot poin 1–5 khusus soal TKP.