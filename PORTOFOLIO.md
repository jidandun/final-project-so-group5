# Portofolio Proyek Akhir Sistem Operasi (Topik 5A)

## 1. Identitas
- **Nama:** Zaidan Rasyid Prihantoro
- **NIM:** 2510512088
- **Kelas / Kelompok:** PBI - Kelompok 05
- **Judul Proyek:** Sistem Otomasi Backup dan Pemulihan Data Linux (Topik 5A)

## 2. Asal Proyek
Proyek ini dikerjakan secara berkelompok untuk memenuhi tugas akhir terintegrasi mata kuliah Sistem Operasi dan Praktikum Sistem Operasi, Program Studi S1 Sistem Informasi, Fakultas Ilmu Komputer, UPN Veteran Jakarta.
- **Tautan Repository Utama:** https://github.com/Adissosis/final-project-so-group5
- **Seluruh Anggota Kelompok:**
  1. Adis Fawaz Guspandi (2510512055)
  2. Hafiz Muhammad Shahzaib (2510512901)
  3. Zaidan Rasyid Prihantoro (2510512088)
  4. Edwardus Jonathan Immanuel (2510512113)
  5. Kenny Tanna Haholongan Pandia (2510512027)

## 3. Kontribusi Pribadi
- Merancang dan mengimplementasikan modul skrip `scripts/03_verify.sh` untuk pembuatan (`generate`) dan pemeriksaan (`check`) integritas berkas arsip `.tar.gz` menggunakan `sha256sum`, lengkap dengan validasi keberadaan berkas, proteksi `chmod 640`, pencatatan log terpusat (`write_log`), dan kode *exit status* eksplisit (`0` untuk lolos dan `4` untuk gagal).
- Melaksanakan pengujian skenario positif dan negatif verifikasi integritas arsip serta mendokumentasikan keluaran terminal aktual pada berkas `evidence/bukti_03_verify.txt`.
- Menyusun bagian **Analisis Konsep Sistem Operasi (Subbab 3.3: Integritas Sistem Berkas & Pembacaan Blok Data)** dan pembahasan **Kasus Uji 3 / TC-03 (Subbab 5.3)** pada laporan akhir kelompok.

## 4. Bukti Kontribusi
- **Commit Implementasi `scripts/03_verify.sh`:** https://github.com/Adissosis/final-project-so-group5/commit/3231bdc
- **Commit Bukti Pengujian H-7 (`evidence/bukti_03_verify.txt`):** https://github.com/Adissosis/final-project-so-group5/commit/6f8f0cc
- **Berkas Relevan:** `scripts/03_verify.sh`, `evidence/bukti_03_verify.txt`, `docs/`

## 5. Skenario Uji Individu (+/-)
- **Tujuan:** Memastikan arsip backup asli lolos verifikasi integritas *checksum* (`exit 0`) dan mendeteksi secara akurat apabila salinan arsip mengalami perubahan atau korupsi data (`exit 4`).
- **Langkah Positif (+):**
  - Menjalankan `./scripts/03_verify.sh check "$ARSIP"` pada arsip `backups/backup_20261203_171813.tar.gz`.
  - **Hasil:** Tercatat log `[INFO] [PID:763] Verifikasi integritas LOLOS`, izin berkas `.sha256` terkonfirmasi `-rw-r-----` (`640`), dan `exit status = 0`.
- **Langkah Negatif (-):**
  - Menyalin arsip ke `/tmp/uji_arsip_zaidan.tar.gz`, membuat *checksum* awal (`c0a10e34...`), memodifikasi isi arsip dengan `echo "TAMBAHAN_DATA_KORUP" >> /tmp/uji_arsip_zaidan.tar.gz` (hash berubah menjadi `28a62c4d...`), lalu menjalankan `./scripts/03_verify.sh check /tmp/uji_arsip_zaidan.tar.gz`.
  - **Hasil:** Tercatat log `[ERROR] [PID:881] Verifikasi integritas GAGAL! Checksum tidak cocok`, dan `exit status = 4`.
- **Verifikasi & Pemulihan:** Nilai hash SHA-256 sebelum dan sesudah modifikasi dibandingkan secara langsung, nilai `$?` diverifikasi tepat setelah perintah dijalankan, lalu berkas uji sementara di `/tmp` dibersihkan dengan `rm -f /tmp/uji_arsip_zaidan.tar.gz*`.

## 6. Analisis Konsep Sistem Operasi
Modul `03_verify.sh` berkaitan langsung dengan konsep **Sistem Berkas, Operasi I/O Pembacaan Blok Data, dan Proteksi Berkas**. Saat `sha256sum` dieksekusi, sistem operasi membaca seluruh aliran *byte* arsip `.tar.gz` secara sekuensial melalui *Virtual File System* (VFS) dan *page/buffer cache* kernel untuk menghasilkan *digest* kriptografis 256-bit. Berkat sifat *avalanche effect*, penambahan beberapa byte saja pada berkas langsung mengubah seluruh nilai hash. Mekanisme ini juga terintegrasi dengan siklus proses *parent-child* ketika `04_restore.sh` memanggil `03_verify.sh` terlebih dahulu untuk mencegah ekstraksi data yang rusak, serta didukung proteksi `chmod 640` agar berkas `.sha256` tidak dapat diubah oleh pengguna luar (*others*).

## 7. Kendala dan Penyelesaian
1. **Kendala Format Baris Windows (`CRLF`) pada WSL:** Saat pengujian awal di direktori `/mnt/c/...`, eksekusi skrip gagal dengan pesan `env: $'bash\r': No such file or directory` karena konversi karakter baris Windows (`CRLF`) dan keterbatasan *permission* sistem berkas NTFS.
   - **Penyelesaian:** Memindahkan *clone* repository ke direktori asli Linux (`~/final-project-so-group5` pada sistem berkas `ext4`), mengatur `git config --global core.autocrlf input`, serta membersihkan karakter `\r` dengan `sed -i 's/\r$//'`.
2. **Kendala Distro WSL Default & Autentikasi Git Push:** Sempat masuk ke distro default `docker-desktop` (`/root`, tanpa `git`) dan terkendala autentikasi password saat `git push`.
   - **Penyelesaian:** Beralih ke distro `Ubuntu` WSL (`zaidan@ZaidanRP`), menggunakan *Personal Access Token (PAT)* GitHub dengan cakupan `repo`, serta mengaktifkan `credential.helper store`.
3. **Isolasi Data Uji Negatif:** Pengujian modifikasi korup tidak dijalankan pada arsip asli di folder `backups/` agar tidak merusak data pencadangan utama, melainkan diisolasi pada salinan di `/tmp` dan dibersihkan setelah selesai.

## 8. Refleksi
- **Hal yang sudah dikuasai:** Pembuatan *shell script* Bash modular dengan struktur `case` dan *exit status* khusus, verifikasi integritas berkas menggunakan `sha256sum`, pengaturan *permission* Linux (`chmod 640`), penyelesaian masalah `CRLF` lintas OS, serta kolaborasi Git dengan *commit* terpisah dan *Personal Access Token*.
- **Hal yang masih perlu dipelajari:** Peningkatan keamanan integritas menggunakan tanda tangan digital (*GPG signature*) agar berkas `.sha256` terlindungi dari pemalsuan oleh pengguna berhak akses tulis, serta otomasi pencadangan berkala menggunakan `systemd timer` dan penyimpanan *off-site*.
