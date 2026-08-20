# Latihan & Kunci Jawaban: Perintah Dasar Terminal / Linux

Dokumen ini berisi kumpulan soal latihan praktis beserta langkah-langkah jawaban (solusi) lengkap untuk menguasai perintah dasar Linux/Terminal:
`cd`, `ls`, `touch`, `mkdir`, `nano`, `cp`, `mv`, `rm`, `cat`, serta `tree` untuk pengecekan struktur folder.

---

## 📌 Ringkasan Singkat Fungsi Perintah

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
Kita akan menginstall tools `tree` terlebih dahulu untuk melihat struktur direktori, lalu membuat direktori kerja kosong baru bernama **`/var/latihan1`**.

> **Persiapan Awal (Jalankan di Terminal):**
> ```bash
> # 1. Install tool 'tree' di awal (Debian/Ubuntu)
> apt update && apt install -y tree
> 
> # 2. Buat direktori kerja kosong baru
> mkdir /var/latihan1
> 
> # 3. Masuk ke direktori tersebut
> cd /var/latihan1
> 
> # 4. Cek lokasi direktori Anda saat ini untuk verifikasi
> pwd
> # Hasil output: /var/latihan1
> 
> # 5. Cek struktur awal direktori (masih kosong)
> tree
> ```

---

## 📑 Soal Latihan & Jawaban Langsung

### 🔹 Skenario 1: Persiapan & Membuat Struktur Folder Baru (`mkdir`, `cd`, `tree`)

**Soal 1.1:**
Buatlah sebuah folder bernama `proyek_latihan` di dalam direktori kerja Anda saat ini.

> **Jawaban:**
> ```bash
> mkdir proyek_latihan
> ```

**Soal 1.2:**
Masuklah ke dalam folder `proyek_latihan` tersebut, lalu verifikasi bahwa Anda berada di dalam folder yang kosong dengan `tree`.

> **Jawaban:**
> ```bash
> cd proyek_latihan
> tree
> ```

**Soal 1.3:**
Buatlah struktur folder bersarang (sub-folder di dalam folder) sekaligus dalam satu perintah: `dokumen/laporan` dan `gambar/backup`. Lalu cek struktur folder dengan `tree`.

> **Jawaban:**
> ```bash
> mkdir -p dokumen/laporan gambar/backup
> tree
> ```
> *Catatan: Opsi `-p` (*parents*) digunakan untuk membuat parent directory jika belum ada.*

---

### 🔹 Skenario 2: Membuat & Mengedit File Teks (`touch`, `nano`, `cat`, `tree`)

**Soal 2.1:**
Buatlah file kosong bernama `catatan.txt` dan `bio.txt` di dalam folder `proyek_latihan`, lalu cek hasilnya dengan `tree`.

> **Jawaban:**
> ```bash
> touch catatan.txt bio.txt
> tree
> ```

**Soal 2.2:**
Isilah file `catatan.txt` dengan teks berikut menggunakan teks editor `nano`:
```text
Halo, ini adalah file latihan perintah dasar Linux.
Belajar Linux itu mudah dan menyenangkan!
```

> **Jawaban:**
> 1. Jalankan perintah berikut di terminal:
>    ```bash
>    nano catatan.txt
>    ```
> 2. Ketikkan teks di atas ke dalam editor.
> 3. Simpan dan keluar dari `nano`:
>    - Tekan `Ctrl + X`
>    - Tekan `Y` (konfirmasi simpan)
>    - Tekan `Enter`

**Soal 2.3:**
Tampilkan seluruh isi dari file `catatan.txt` ke layar terminal tanpa membuka editor.

> **Jawaban:**
> ```bash
> cat catatan.txt
> ```

---

### 🔹 Skenario 3: Menyalin & Memindahkan File/Folder (`cp`, `mv`, `tree`)

**Soal 3.1:**
Salin (*copy*) file `catatan.txt` ke dalam folder `dokumen` dengan nama file baru `catatan_copy.txt`. Lakukan verifikasi dengan `ls` dan `cat` untuk memastikan file tersalin dan isinya sama dengan file asli, lalu cek struktur dengan `tree`.

> **Jawaban:**
> ```bash
> cp catatan.txt dokumen/catatan_copy.txt
> ls dokumen/
> cat dokumen/catatan_copy.txt
> tree
> ```

**Soal 3.2:**
Ubah nama (*rename*) file `bio.txt` menjadi `biodata.txt`. Cek hasilnya dengan `tree`.

> **Jawaban:**
> ```bash
> mv bio.txt biodata.txt
> tree
> ```

**Soal 3.3:**
Pindahkan file `biodata.txt` ke dalam folder `dokumen/laporan/`. Cek hasilnya dengan `tree`.

> **Jawaban:**
> ```bash
> mv biodata.txt dokumen/laporan/
> tree
> ```

**Soal 3.4:**
Salin seluruh folder `dokumen` beserta isi didalamnya menjadi folder baru bernama `dokumen_cadangan`. Verifikasi isi file hasil salinannya (`dokumen_cadangan/catatan_copy.txt`) dengan `ls` dan `cat`, lalu tampilkan struktur akhirnya dengan `tree`.

> **Jawaban:**
> ```bash
> cp -r dokumen dokumen_cadangan
> ls dokumen_cadangan
> cat dokumen_cadangan/catatan_copy.txt
> tree
> ```
> *Catatan: Opsi `-r` (*recursive*) wajib digunakan saat menyalin folder beserta isinya.*

---

### 🔹 Skenario 4: Verifikasi & Menghapus File/Folder (`tree`, `rm`, `cd`)

**Soal 4.1:**
Tampilkan seluruh hirarki file dan folder yang ada di dalam folder saat ini.

> **Jawaban:**
> ```bash
> tree
> ```

**Soal 4.2:**
Hapus file `catatan.txt` yang berada di folder utama `proyek_latihan`, lalu verifikasi dengan `tree`.

> **Jawaban:**
> ```bash
> rm catatan.txt
> tree
> ```

**Soal 4.3:**
Hapus folder `gambar` beserta seluruh sub-folder/isinya, lalu verifikasi dengan `tree`.

> **Jawaban:**
> ```bash
> rm -rf gambar
> tree
> ```

**Soal 4.4:**
Keluar dari folder `proyek_latihan` (kembali ke folder sebelumnya / parent directory) dan cek struktur folder utama dengan `tree`.

> **Jawaban:**
> ```bash
> cd ..
> tree
> ```

---

## 🧪 Tantangan Mandiri (Simulasi Studi Kasus Kompleks)

Cobalah jalankan instruksi di bawah ini berturut-turut dari awal hingga akhir untuk menguji pemahaman Anda:

1. Buat folder `tugas_server`.
2. Masuk ke `tugas_server` dan buat file `web.config`.
3. Isi file `web.config` dengan kalimat `port=8080` memakai `nano`.
4. Cek isi `web.config` menggunakan `cat`.
5. Salin `web.config` ke file `web.config.bak`.
6. Buat folder `backup` di dalam `tugas_server`, lalu pindahkan `web.config.bak` ke dalam folder `backup`. Cek dengan `tree`.
7. Hapus file `web.config` (file asli).
8. Kembalikan file dari `backup/web.config.bak` ke folder utama dengan nama `web.config`. Cek dengan `tree`.
9. Keluar ke folder asal dan hapus seluruh folder `tugas_server`. Cek hasil akhir dengan `tree`.

> **Kunci Jawaban Tantangan Mandiri:**
> ```bash
> # 1 & 2
> mkdir tugas_server
> cd tugas_server
> touch web.config
>
> # 3 & 4
> nano web.config        # isi dengan: port=8080 lalu save (Ctrl+X -> Y -> Enter)
> cat web.config
>
> # 5 & 6
> cp web.config web.config.bak
> ls .
> cat web.config.bak
> mkdir backup
> mv web.config.bak backup/
> tree
>
> # 7 & 8
> rm web.config
> mv backup/web.config.bak ./web.config
> tree
>
> # 9
> cd ..
> rm -rf tugas_server
> tree
> ```
