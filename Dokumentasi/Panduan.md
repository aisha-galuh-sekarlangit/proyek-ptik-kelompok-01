# Panduan Kerja Tim

Panduan ini dibuat oleh Team Leader sebagai acuan alur kerja kelompok selama praktikum.

## Aturan Dasar

1. Jangan mengerjakan tugas langsung pada branch `main`.
2. Setiap anggota bekerja pada branch masing-masing dengan nama sesuai tugas.
3. Setiap anggota menggunakan akun GitHub sendiri dan tidak membagikan password atau token.
4. Perubahan hanya masuk ke `main` melalui Pull Request yang sudah ditinjau.

## Langkah Kerja

1. Clone repository:
   ```
   git clone https://github.com/aisha-galuh-sekarlangit/proyek-ptik-kelompok-01.git
   cd proyek-ptik-kelompok-01
   ```
2. Buat branch sendiri:
   ```
   git switch -c nama-branch
   ```
3. Edit atau buat file sesuai tugas, lalu simpan perubahan:
   ```
   git status
   git add .
   git commit -m "Pesan commit yang jelas"
   ```
4. Kirim branch ke GitHub:
   ```
   git push -u origin nama-branch
   ```
5. Buat Pull Request di GitHub dengan base `main` dan compare branch sendiri.
6. Anggota lain meninjau tab Files changed dan memberi komentar atau persetujuan.
7. Team Leader atau anggota yang ditunjuk melakukan Merge pull request.
8. Sinkronkan repository lokal setelah merge:
   ```
   git switch main
   git pull origin main
   ```

## Penamaan Branch

| Branch | Isi |
|--------|-----|
| fitur-panduan | dokumentasi/panduan.md |
| fitur-readme | README.md |
| fitur-dokumentasi | dokumentasi/fitur.md |
| fitur-anggota | anggota/daftar-anggota.md |
| fitur-pemeriksaan | pengujian/hasil-pemeriksaan.md |

## Penulisan Pesan Commit

- Gunakan kalimat singkat dan jelas, misalnya `Menambahkan dokumentasi fitur`.
- Satu commit berisi satu pekerjaan yang saling berkaitan.

## Jika Terjadi Merge Conflict

1. Jangan panik, konflik adalah hal wajar pada kerja tim.
2. Buka file yang konflik dan cari penanda `<<<<<<<`, `=======`, dan `>>>>>>>`.
3. Pilih atau gabungkan isi yang disepakati bersama, lalu hapus semua penanda.
4. Jalankan `git add nama-file` dan `git commit -m "Menyelesaikan merge conflict"`.
