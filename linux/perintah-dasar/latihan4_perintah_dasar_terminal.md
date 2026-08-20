# Latihan 4: Perintah Dasar Terminal / Linux (Tantangan Mandiri 1)

Dokumen ini dirancang sebagai **Evaluasi / Uji Kompetensi Mandiri (Tanpa Kunci Jawaban)**. Dokumen ini berisi skenario tantangan komprehensif menguji seluruh perintah dasar Linux yang telah dipelajari:
`cd`, `ls`, `touch`, `mkdir`, `nano`, `cp`, `mv`, `rm`, `cat`, serta `tree` untuk verifikasi struktur direktori.

---

## 📌 Ringkasan Singkat Perintah

| Perintah | Fungsi Utama |
| :--- | :--- |
| `mkdir` | Membuat direktori (folder) baru |
| `cd` | Pindah/navigasi direktori (*Change Directory*) |
| `ls` | Menampilkan isi direktori (*List*) |
| `tree` | Menampilkan struktur folder dan file dalam bentuk pohon/hirarki |
| `touch` | Membuat file kosong baru |
| `nano` | Editor teks berbasis terminal untuk mengedit file |
| `cat` | Menampilkan isi file teks langsung di terminal |
| `cp` | Menyalin (*Copy*) file atau folder |
| `mv` | Memindahkan (*Move*) atau mengubah nama (*Rename*) file/folder |
| `rm` | Menghapus (*Remove*) file atau folder |

---

## 📌 Ketentuan & Persiapan Direktori Kerja Awal

Sebelum memulai latihan, pastikan Anda sudah masuk sebagai user root (`sudo su`).
Seluruh tantangan akan dikerjakan di dalam direktori kerja kosong **`/opt/latihan4`**.

> **Persiapan Awal (Jalankan di Terminal):**
> ```bash
> # 1. Buat direktori kerja kosong baru
> mkdir /opt/latihan4
> 
> # 2. Masuk ke direktori tersebut
> cd /opt/latihan4
> 
> # 3. Cek lokasi direktori Anda saat ini
> pwd
> # Hasil output: /opt/latihan4
> 
> # 4. Cek struktur awal direktori (masih kosong)
> tree
> ```

---

## 🧪 Tantangan Mandiri: Deploy Aplikasi Web "Sistem Informasi Siswa"

Kerjakan instruksi berikut secara berurutan langsung dari terminal Anda:

1. Buat folder bernama `sisfo_siswa`, lalu masuk ke dalam folder tersebut (`cd sisfo_siswa`).
2. Buat struktur direktori `app/models`, `app/views`, dan `config` sekaligus. Cek hasilnya dengan `tree`.
3. Buat file `config/database.php` dan file `app/views/index.php`.
4. Isi file `config/database.php` menggunakan `nano` dengan teks berikut:
   ```php
   <?php $db_host = "localhost"; $db_name = "db_siswa"; ?>
   ```
   *(Cara simpan nano: Tekan `Ctrl + X` -> `Y` -> `Enter`)*
5. Tampilkan isi file `config/database.php` ke terminal dengan `cat`.
6. Salin file `config/database.php` menjadi `config/database.php.bak`. Verifikasi file baru dengan `ls config/` dan cek isinya dengan `cat config/database.php.bak`.
7. Buat folder `backup_system` di dalam `sisfo_siswa`.
8. Pindahkan file `config/database.php.bak` ke dalam folder `backup_system/`. Cek struktur direktori dengan `tree`.
9. Ubah nama file `backup_system/database.php.bak` menjadi `backup_system/db_sec.php`. Cek hasilnya dengan `tree`.
10. Salin seluruh folder `app` beserta isinya menjadi folder `app_backup`. Verifikasi isi salinannya dengan `ls app_backup/` dan tampilkan hirarki dengan `tree`.
11. Hapus file `config/database.php` asli.
12. Kembalikan file dari `backup_system/db_sec.php` ke lokasi `config/database.php`.
13. Hapus folder `app_backup` beserta isinya menggunakan `rm -rf`.
14. Keluar dari folder `sisfo_siswa` (kembali ke `/opt/latihan4`) dan hapus seluruh folder `sisfo_siswa`. Cek struktur akhir dengan `tree`.
