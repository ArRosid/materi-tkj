# Latihan 2 & Kunci Jawaban: Perintah Dasar Terminal / Linux

Dokumen ini berisi kumpulan soal latihan praktis tingkat lanjut (studi kasus alur alternatif) untuk melatih kembali 9 perintah dasar Linux/Terminal:
`cd`, `ls`, `touch`, `mkdir`, `nano`, `cp`, `mv`, `rm`, `cat`, serta `tree` untuk pengecekan hirarki struktur direktori.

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
Kita akan membuat direktori kerja kosong baru bernama **`/var/latihan2`**.

> **Persiapan Awal (Jalankan di Terminal):**
> ```bash
> # 1. Buat direktori kerja kosong baru
> mkdir /var/latihan2
> 
> # 2. Masuk ke direktori tersebut
> cd /var/latihan2
> 
> # 3. Cek lokasi direktori Anda saat ini
> pwd
> # Hasil output: /var/latihan2
> 
> # 4. Cek struktur awal direktori (masih kosong)
> tree
> ```

---

## 📑 Soal Latihan & Jawaban Langsung (Alur Studi Kasus 2)

### 🔹 Skenario 1: Manajemen Web Server & Konfigurasi (`mkdir`, `cd`, `touch`, `nano`, `cat`, `tree`)

**Soal 1.1:**
Buatlah folder bernama `proyek_web` di dalam `/var/latihan2`, lalu masuk ke dalam folder tersebut dan cek dengan `tree`.

> **Jawaban:**
> ```bash
> mkdir proyek_web
> cd proyek_web
> tree
> ```

**Soal 1.2:**
Buatlah struktur folder `public_html/assets` dan `config` sekaligus di dalam `proyek_web`. Cek hasilnya dengan `tree`.

> **Jawaban:**
> ```bash
> mkdir -p public_html/assets config
> tree
> ```

**Soal 1.3:**
Buat file baru `config/app.conf` dan `public_html/index.html`.

> **Jawaban:**
> ```bash
> touch config/app.conf public_html/index.html
> tree
> ```

**Soal 1.4:**
Isi file `public_html/index.html` menggunakan `nano` dengan teks berikut:
```html
<h1>Selamat Datang di Server Latihan 2</h1>
```
*Catatan simpan nano: Tekan `Ctrl + X` -> `Y` -> `Enter`.*

Lalu tampilkan isinya menggunakan `cat`.

> **Jawaban:**
> ```bash
> nano public_html/index.html
> cat public_html/index.html
> ```

---

### 🔹 Skenario 2: Backup & Duplikasi Data Server (`cp`, `ls`, `cat`, `tree`)

**Soal 2.1:**
Buat folder `backup_harian` di dalam folder `proyek_web`. Cek hasilnya dengan `tree`.

> **Jawaban:**
> ```bash
> mkdir backup_harian
> tree
> ```

**Soal 2.2:**
Salin file `public_html/index.html` ke dalam folder `backup_harian/index.html.bak`.
Verifikasi bahwa file terbuat menggunakan `ls`, cek isinya dengan `cat`, lalu lihat struktur folder dengan `tree`.

> **Jawaban:**
> ```bash
> cp public_html/index.html backup_harian/index.html.bak
> ls backup_harian/
> cat backup_harian/index.html.bak
> tree
> ```

**Soal 2.3:**
Salin seluruh direktori `config` beserta isinya menjadi `config_backup`.
Verifikasi isi salinannya menggunakan `ls` dan `cat config_backup/app.conf`, lalu cek struktur dengan `tree`.

> **Jawaban:**
> ```bash
> cp -r config config_backup
> ls config_backup
> cat config_backup/app.conf
> tree
> ```

---

### 🔹 Skenario 3: Restrukturisasi & Pemindahan File (`mv`, `tree`)

**Soal 3.1:**
Ubah nama (*rename*) folder `backup_harian` menjadi `arsip_backup`. Verifikasi hasilnya dengan `tree`.

> **Jawaban:**
> ```bash
> mv backup_harian arsip_backup
> tree
> ```

**Soal 3.2:**
Pindahkan file `config_backup/app.conf` ke dalam folder `arsip_backup/`. Cek struktur direktori dengan `tree`.

> **Jawaban:**
> ```bash
> mv config_backup/app.conf arsip_backup/
> tree
> ```

---

### 🔹 Skenario 4: Pembersihan & Rotasi Data (`rm`, `cd`, `tree`)

**Soal 4.1:**
Hapus file `public_html/index.html`, lalu verifikasi dengan `tree`.

> **Jawaban:**
> ```bash
> rm public_html/index.html
> tree
> ```

**Soal 4.2:**
Hapus folder `config_backup` yang sudah kosong besertaisinya dengan `rm -rf`, lalu cek hasilnya dengan `tree`.

> **Jawaban:**
> ```bash
> rm -rf config_backup
> tree
> ```

**Soal 4.3:**
Keluar dari folder `proyek_web` (kembali ke `/var/latihan2`) dan tampilkan hirarki akhir seluruh sistem dengan `tree`.

> **Jawaban:**
> ```bash
> cd ..
> tree
> ```

---

## 🧪 Tantangan Mandiri Latihan 2 (Studi Kasus Toko Online)

Kerjakan instruksi di bawah ini secara berurutan:

1. Buat folder `toko_online`, lalu masuk ke dalamnya (`cd toko_online`).
2. Buat folder `produk` dan file `produk/katalog.txt`.
3. Isi `produk/katalog.txt` dengan teks `1. Laptop - Rp 7.000.000` menggunakan `nano` (Save: `Ctrl+X` -> `Y` -> `Enter`).
4. Tampilkan isi `produk/katalog.txt` dengan `cat`.
5. Salin `produk/katalog.txt` menjadi `produk/katalog_cadangan.txt`. Verifikasi salinan dengan `ls` dan `cat produk/katalog_cadangan.txt`.
6. Buat folder `draft`.
7. Pindahkan `produk/katalog_cadangan.txt` ke dalam folder `draft/`. Cek dengan `tree`.
8. Ubah nama file `draft/katalog_cadangan.txt` menjadi `draft/katalog_v2.txt`. Cek dengan `tree`.
9. Hapus file asli `produk/katalog.txt`.
10. Keluar dari folder (`cd ..`) dan hapus seluruh folder `toko_online`. Cek dengan `tree`.

> **Kunci Jawaban Tantangan Mandiri 2:**
> ```bash
> # 1 & 2
> mkdir toko_online
> cd toko_online
> mkdir produk
> touch produk/katalog.txt
>
> # 3 & 4
> nano produk/katalog.txt    # isi teks lalu save (Ctrl+X -> Y -> Enter)
> cat produk/katalog.txt
>
> # 5
> cp produk/katalog.txt produk/katalog_cadangan.txt
> ls produk/
> cat produk/katalog_cadangan.txt
>
> # 6 & 7
> mkdir draft
> mv produk/katalog_cadangan.txt draft/
> tree
>
> # 8
> mv draft/katalog_cadangan.txt draft/katalog_v2.txt
> tree
>
> # 9
> rm produk/katalog.txt
> tree
>
> # 10
> cd ..
> rm -rf toko_online
> tree
> ```
