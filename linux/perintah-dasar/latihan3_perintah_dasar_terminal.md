# Latihan 3 & Kunci Jawaban: Perintah Dasar Terminal / Linux

Dokumen ini berisi kumpulan soal latihan praktis tingkat lanjut (studi kasus alur 3: Manajemen Log & Sistem) untuk mengasah kembali 9 perintah dasar Linux/Terminal:
`cd`, `ls`, `touch`, `mkdir`, `nano`, `cp`, `mv`, `rm`, `cat`, serta `tree` untuk mengecek hirarki direktori.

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
Kita akan membuat direktori kerja kosong baru bernama **`/etc/latihan3`**.

> **Persiapan Awal (Jalankan di Terminal):**
> ```bash
> # 1. Buat direktori kerja kosong baru
> mkdir /etc/latihan3
> 
> # 2. Masuk ke direktori tersebut
> cd /etc/latihan3
> 
> # 3. Cek lokasi direktori Anda saat ini
> pwd
> # Hasil output: /etc/latihan3
> 
> # 4. Cek struktur awal direktori (masih kosong)
> tree
> ```

---

## 📑 Soal Latihan & Jawaban Langsung (Alur Studi Kasus 3)

### 🔹 Skenario 1: Manajemen Sistem Log & Ruang Kerja (`mkdir`, `cd`, `touch`, `nano`, `cat`, `tree`)

**Soal 1.1:**
Buatlah folder bernama `sistem_log` di dalam `/etc/latihan3`, masuk ke dalamnya, lalu cek dengan `tree`.

> **Jawaban:**
> ```bash
> mkdir sistem_log
> cd sistem_log
> tree
> ```

**Soal 1.2:**
Buatlah sub-folder `sistem_log/aplikasi` dan `sistem_log/error`. Cek struktur direktori dengan `tree`.

> **Jawaban:**
> ```bash
> mkdir -p aplikasi error
> tree
> ```

**Soal 1.3:**
Buat dua file log kosong: `aplikasi/sys.log` dan `error/error.log`.

> **Jawaban:**
> ```bash
> touch aplikasi/sys.log error/error.log
> tree
> ```

**Soal 1.4:**
Isilah file `error/error.log` menggunakan `nano` dengan baris teks berikut:
```text
[ERROR] 500 Internal Server Error - DB Connection Failed
```
*Catatan simpan nano: Tekan `Ctrl + X` -> `Y` -> `Enter`.*

Lalu tampilkan isinya di terminal dengan perintah `cat`.

> **Jawaban:**
> ```bash
> nano error/error.log
> cat error/error.log
> ```

---

### 🔹 Skenario 2: Rotasi & Duplikasi File Log (`cp`, `ls`, `cat`, `tree`)

**Soal 2.1:**
Buatlah direktori bernama `arsip_bulanan` di dalam `sistem_log`. Cek dengan `tree`.

> **Jawaban:**
> ```bash
> mkdir arsip_bulanan
> tree
> ```

**Soal 2.2:**
Salin file `error/error.log` ke dalam folder `arsip_bulanan/` dengan nama baru `error_januari.log`.
Verifikasi keberadaan filenya dengan `ls arsip_bulanan/`, cek isi salinannya dengan `cat arsip_bulanan/error_januari.log`, lalu tampilkan hirarki dengan `tree`.

> **Jawaban:**
> ```bash
> cp error/error.log arsip_bulanan/error_januari.log
> ls arsip_bulanan/
> cat arsip_bulanan/error_januari.log
> tree
> ```

**Soal 2.3:**
Salin seluruh direktori `aplikasi` beserta isinya menjadi `aplikasi_bak`.
Cek keberadaan folder dengan `ls aplikasi_bak/`, verifikasi isinya dengan `cat aplikasi_bak/sys.log`, lalu tampilkan struktur dengan `tree`.

> **Jawaban:**
> ```bash
> cp -r aplikasi aplikasi_bak
> ls aplikasi_bak/
> cat aplikasi_bak/sys.log
> tree
> ```

---

### 🔹 Skenario 3: Pengorganisasian Kembali & Pemindahan Log (`mv`, `tree`)

**Soal 3.1:**
Ubah nama (*rename*) file `aplikasi/sys.log` menjadi `aplikasi/app_debug.log`. Cek hasilnya dengan `tree`.

> **Jawaban:**
> ```bash
> mv aplikasi/sys.log aplikasi/app_debug.log
> tree
> ```

**Soal 3.2:**
Pindahkan seluruh folder `arsip_bulanan` ke dalam folder `error/`. Cek struktur direktori terbaru dengan `tree`.

> **Jawaban:**
> ```bash
> mv arsip_bulanan error/
> tree
> ```

---

### 🔹 Skenario 4: Pembersihan Log Lama (`rm`, `cd`, `tree`)

**Soal 4.1:**
Hapus file `aplikasi/app_debug.log`, lalu cek struktur direktori dengan `tree`.

> **Jawaban:**
> ```bash
> rm aplikasi/app_debug.log
> tree
> ```

**Soal 4.2:**
Hapus folder `aplikasi_bak` beserta seluruh isinya dengan `rm -rf`, lalu verifikasi dengan `tree`.

> **Jawaban:**
> ```bash
> rm -rf aplikasi_bak
> tree
> ```

**Soal 4.3:**
Keluar dari direktori `sistem_log` (kembali ke `/etc/latihan3`) dan tampilkan struktur hirarki akhirnya dengan `tree`.

> **Jawaban:**
> ```bash
> cd ..
> tree
> ```

---

## 🧪 Tantangan Mandiri Latihan 3 (Studi Kasus Database Backup)

Kerjakan instruksi berikut secara berurutan:

1. Buat folder `db_manager`, lalu masuk ke dalamnya (`cd db_manager`).
2. Buat folder `main_db` dan buat file `main_db/dump.sql`.
3. Isi `main_db/dump.sql` dengan teks `INSERT INTO users VALUES (1, 'Admin');` menggunakan `nano` (Save: `Ctrl+X` -> `Y` -> `Enter`).
4. Tampilkan isi `main_db/dump.sql` menggunakan `cat`.
5. Salin `main_db/dump.sql` menjadi `main_db/dump_copy.sql`. Verifikasi dengan `ls main_db/` dan `cat main_db/dump_copy.sql`.
6. Buat folder `storage_backup`.
7. Pindahkan file `main_db/dump_copy.sql` ke dalam folder `storage_backup/`. Cek dengan `tree`.
8. Ubah nama file `storage_backup/dump_copy.sql` menjadi `storage_backup/backup_final.sql`. Cek dengan `tree`.
9. Hapus file asli `main_db/dump.sql`.
10. Keluar ke folder asal (`cd ..`) dan hapus seluruh folder `db_manager`. Cek hasil akhir dengan `tree`.

> **Kunci Jawaban Tantangan Mandiri 3:**
> ```bash
> # 1 & 2
> mkdir db_manager
> cd db_manager
> mkdir main_db
> touch main_db/dump.sql
>
> # 3 & 4
> nano main_db/dump.sql     # isi teks lalu save (Ctrl+X -> Y -> Enter)
> cat main_db/dump.sql
>
> # 5
> cp main_db/dump.sql main_db/dump_copy.sql
> ls main_db/
> cat main_db/dump_copy.sql
>
> # 6 & 7
> mkdir storage_backup
> mv main_db/dump_copy.sql storage_backup/
> tree
>
> # 8
> mv storage_backup/dump_copy.sql storage_backup/backup_final.sql
> tree
>
> # 9
> rm main_db/dump.sql
> tree
>
> # 10
> cd ..
> rm -rf db_manager
> tree
> ```
