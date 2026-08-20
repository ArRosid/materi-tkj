# Latihan 5: Perintah Dasar Terminal / Linux (Tantangan Mandiri 2)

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
Seluruh tantangan akan dikerjakan di dalam direktori kerja kosong **`/opt/latihan5`**.

> **Persiapan Awal (Jalankan di Terminal):**
> ```bash
> # 1. Buat direktori kerja kosong baru
> mkdir /opt/latihan5
> 
> # 2. Masuk ke direktori tersebut
> cd /opt/latihan5
> 
> # 3. Cek lokasi direktori Anda saat ini
> pwd
> # Hasil output: /opt/latihan5
> 
> # 4. Cek struktur awal direktori (masih kosong)
> tree
> ```

---

## 🧪 Tantangan Mandiri: Migrasi Service Server DNS & DHCP

Kerjakan instruksi berikut secara berurutan langsung dari terminal Anda:

1. Buat folder `network_services`, lalu masuk ke dalamnya (`cd network_services`).
2. Buat folder `dns` dan folder `dhcp`.
3. Buat file `dns/named.conf` dan file `dhcp/dhcpd.conf`.
4. Isi file `dns/named.conf` dengan teks `zone "sekolah.sch.id" { type master; };` menggunakan `nano` (Save: `Ctrl+X` -> `Y` -> `Enter`).
5. Tampilkan isi `dns/named.conf` menggunakan `cat`.
6. Salin `dns/named.conf` ke folder `dhcp/named.conf.backup`. Verifikasi dengan `ls dhcp/` dan `cat dhcp/named.conf.backup`.
7. Ubah nama file `dhcp/named.conf.backup` menjadi `dhcp/dns_external.bak`. Cek dengan `tree`.
8. Hapus file `dns/named.conf`.
9. Pindahkan file `dhcp/dns_external.bak` kembali ke dalam folder `dns/` dengan nama `named.conf`. Cek dengan `tree`.
10. Keluar dari folder (`cd ..`) dan hapus folder `network_services` secara permanen. Cek hasil akhir dengan `tree`.
