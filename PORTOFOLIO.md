# Portofolio Individu — Proyek Akhir Sistem Operasi & Praktikum Sistem Operasi

## 1. Identitas
- **Nama:** Zaidan Rasyid Prihantoro
- **NIM:** 2510512088
- **Kelas / Kelompok:** PBI - Kelompok 05
- **Judul Proyek:** Sistem Otomasi Backup dan Pemulihan Data Linux (Topik 5A)

## 2. Asal Proyek
- **Repository Utama Kelompok:** https://github.com/Adissosis/final-project-so-group5
- **Anggota Kelompok:**
  1. Adis Fawaz Guspandi (2510512055)
  2. Hafiz Muhammad Shahzaib (2510512901)
  3. Zaidan Rasyid Prihantoro (2510512088)
  4. Edwardus Jonathan Immanuel (2510512113)
  5. Kenny Tanna Haholongan Pandia (2510512027)

## 3. Kontribusi Pribadi
- **Pengembangan Script:** Merancang dan mengimplementasikan `scripts/03_verify.sh` (Modul 03) yang menyediakan mode `generate` dan `check` menggunakan `sha256sum`, pembatasan hak akses `chmod 640`, pencatatan log ke `logs/backup.log`, serta penanganan error dengan kode status `exit 4`.
- **Pengujian & Bukti Uji:** Melaksanakan pengujian Test Case 3 (`TC-03`) untuk pemeriksaan izin berkas (`chmod 640`), verifikasi arsip asli (`exit 0`), dan deteksi salinan arsip yang diubah (`exit 4`), lalu mendokumentasikan hasilnya pada `evidence/bukti_03_verify.txt`.
- **Penulisan Laporan Akhir:** Menyusun **Chapter III Subbab 3.3** (*File System Integrity and Data Block Hashing*), **Chapter IV Subbab 4.1–4.2** (*Core Components, Configuration, and Execution/Recovery Instructions*), serta **Chapter V Subbab 5.3** (`TC-03` dan pembahasannya) pada dokumen laporan kelompok.

## 4. Bukti Kontribusi (Tautan Berkas & Commit)
- **Script Verifikasi (`scripts/03_verify.sh`):** https://github.com/Adissosis/final-project-so-group5/blob/main/scripts/03_verify.sh
- **Bukti Pengujian (`evidence/bukti_03_verify.txt`):** https://github.com/Adissosis/final-project-so-group5/blob/main/evidence/bukti_03_verify.txt
- **Daftar Commit:**
  - `3231bdc` — Menambahkan script `03_verify.sh` (https://github.com/Adissosis/final-project-so-group5/commit/3231bdc)
  - `6f8f0cc` — Menambahkan bukti uji verifikasi checksum H-7 oleh Zaidan (`03_verify.sh`) (https://github.com/Adissosis/final-project-so-group5/commit/6f8f0cc)
  - `d1a6852` — Penyesuaian format `bukti_03_verify.txt` (https://github.com/Adissosis/final-project-so-group5/commit/d1a6852)

## 5. Skenario Individu (`TC-03` — Verifikasi Integritas Checksum)
- **Tujuan:** Memastikan `scripts/03_verify.sh` mengamankan berkas `.sha256` dengan izin `chmod 640`, meloloskan arsip asli yang utuh (`exit 0`), dan mendeteksi serta menolak salinan arsip yang berubah/rusak (`exit 4`).
- **Langkah & Hasil Positif (+):**
  - Memeriksa izin file `.sha256` dengan `ls -l "${ARSIP}.sha256"` → hasil `-rw-r-----` (`640`).
  - Menjalankan `./scripts/03_verify.sh check "$ARSIP"` pada `backups/backup_20261203_171813.tar.gz` → hasil tercatat `[INFO] Verifikasi integritas LOLOS` (`PID:763`) dan `exit status 0`.
- **Langkah & Hasil Negatif (-):**
  - Menyalin arsip asli ke `/tmp/uji_arsip_zaidan.tar.gz` dan membuat file checksum awalnya via `./scripts/03_verify.sh generate /tmp/uji_arsip_zaidan.tar.gz` (`PID:813`, SHA-256 awal `c0a10e34...`).
  - Menambahkan teks `TAMBAHAN_DATA_KORUP` ke salinan tersebut sehingga nilai SHA-256 berubah menjadi `28a62c4d...`.
  - Menjalankan `./scripts/03_verify.sh check /tmp/uji_arsip_zaidan.tar.gz` → sistem menolak dengan pesan `[ERROR] Verifikasi integritas GAGAL! Checksum '/tmp/uji_arsip_zaidan.tar.gz' tidak cocok` (`PID:881`) dan `exit status 4`.
- **Verifikasi & Pembersihan:** Seluruh keluaran perintah, nilai hash, dan exit status telah diverifikasi di `evidence/bukti_03_verify.txt`, lalu berkas uji sementara dibersihkan dengan `rm -f /tmp/uji_arsip_zaidan.tar.gz /tmp/uji_arsip_zaidan.tar.gz.sha256`.

## 6. Analisis Konsep Sistem Operasi
- **Sistem Berkas & I/O Sekuensial:** Tidak seperti pengecekan metadata inode (`st_size` atau `mtime`) yang tidak mendeteksi perubahan isi dengan ukuran tetap, perintah `sha256sum` membuka *file descriptor* arsip dan melakukan pemanggilan sistem `read()` secara berurutan melalui Linux VFS dan *Page Cache* pada setiap blok data hingga akhir berkas (*EOF*).
- **Integritas Data (*Avalanche Effect*):** Perubahan sekecil beberapa byte pada isi arsip langsung mengubah seluruh nilai digest SHA-256 256-bit (`c0a10e34...` menjadi `28a62c4d...`). Mekanisme ini dimanfaatkan modul pemulihan (`04_restore.sh`) sebagai gerbang wajib pra-ekstraksi agar arsip rusak ditolak sebelum menyentuh direktori pemulihan.
- **Proteksi (*Discretionary Access Control*):** Pengaturan `chmod 640` (`-rw-r-----`) pada berkas `.sha256` memastikan hanya pemilik yang dapat menulis atau memperbarui checksum referensi, anggota grup berwenang hanya dapat membaca, dan pengguna di luar grup ditolak aksesnya.

## 7. Kendala yang Dialami dan Penyelesaiannya
1. **Perbedaan Format Baris Windows (`CRLF`) dan Linux (`LF`) Saat Uji Coba Awal:** Pengujian script yang di-*checkout* di Windows ke dalam lingkungan Linux berisiko gagal akibat karakter `\r`. Kendala ini diselesaikan dengan melakukan pengujian pada direktori Linux terisolasi berformat `LF` serta mengambil bukti uji resmi langsung di lingkungan Linux (`ZaidanRP`).
2. **Perilaku Path Absolut pada Berkas `.sha256` Saat Menguji Salinan Arsip:** Karena `sha256sum "$ARCHIVE_PATH"` menulis path berkas ke dalam `.sha256`, menyalin file `.tar.gz` beserta `.sha256`-nya langsung ke `/tmp/` tetap akan mengarahkan `sha256sum -c` ke path arsip asli. Penyelesaian saat pengujian dilakukan dengan menjalankan `./scripts/03_verify.sh generate` terlebih dahulu pada salinan `/tmp/uji_arsip_zaidan.tar.gz` sebelum salinan dimodifikasi, sehingga pengecekan benar-benar menguji file salinan yang diubah.

## 8. Refleksi
- **Hal yang Sudah Dikuasai:** Penulisan *shell script* modular di Bash dengan validasi input dan *exit code* yang konsisten, penerapan verifikasi integritas tingkat blok menggunakan `sha256sum`, pengelolaan hak akses file Linux (`chmod 640`), serta alur kerja kolaborasi Git (branch, commit bertahap, dan sinkronisasi *fork*).
- **Hal yang Masih Perlu Dipelajari:** Pengembangan `03_verify.sh` agar perbandingan hash tidak bergantung pada path tertanam di file `.sha256`, serta integrasi enkripsi payload (misalnya GPG) dan replikasi *backup* ke server jarak jauh.

---
*Catatan Atribusi: Proyek ini dikerjakan secara berkelompok oleh Kelompok 05 (Kelas PBI) dan bukan karya individu semata. Implementasi menggunakan utilitas standar Linux (`bash`, `sha256sum`, `chmod`, `awk`) tanpa menyalin kode pihak ketiga secara tidak sah.*
