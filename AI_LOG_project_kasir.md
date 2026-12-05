# AI_LOG - Catatan Penggunaan AI

Dokumen ini berisi catatan jujur tentang penggunaan AI pada projek **Kasir Pintar - Toko Mallcell**.

## Ringkasan

| Hal | Keterangan | 
| ----- | ----- | 
| Pembuat | AHMAD HIKMAL FAUZI SHOBIH - XI TKJ 1 | 
| AI yang dipakai | Gemini (Google) & Claude (Anthropic) | 
| Tingkat bantuan AI | SEDANG | 
| Bagian yang saya kerjakan sendiri | menguji program, membuat database awal, menyesuaikan variabel | 
| Bagian yang dibantu AI | Pembuatan flowchart, dokumentasi repository (README ), pengembangan fitur kasir GUI (Tkinter + SQLite), pencatatan transaksi ke DB. | 

## Catatan Penggunaan

### 1. 5 Desember 2026 - Membuat flowchart

* **Tool:** Claude

* **Tujuan:** Membuat flowchart alur program sesuai ketentuan Bagian 4 juknis video.

* **Prompt yang saya tulis:**

  > buatkan flowchart dari project saya sesuai dengan juknis diatas
  > (saya melampirkan `main.py` dan file juknis PDF)

* **Jawaban AI (ringkas):** Claude membaca `main.py` lalu membuat 6 gambar flowchart (alur utama, tambah keranjang, hapus/update keranjang, proses transaksi, kelola stok, cetak struk) memakai Graphviz, disimpan di folder `docs/`.

* **Yang saya ubah / perbaiki / tolak:** apa yang kamu periksa atau ubah. Jika belum, cek dulu flowchart dengan kodemu lalu tulis hasilnya.

* **Cara saya memastikan jawaban benar:** mencocokkan setiap kotak/percabangan dengan baris kode di main.py

* **Yang saya pelajari :** perbedaan percabangan dan perulangan pada alur program

### 2. 2 Desember 2026 - Membuat README.md

* **Tool:** Claude

* **Tujuan:** Menyusun dokumentasi repository sesuai ketentuan nomor 4 juknis.

* **Prompt yang saya tulis:**

  > buatkan README .md project saya

* **Jawaban AI (ringkas):** Claude membuat `README.md` (deskripsi, fitur, cara menjalankan, struktur folder)

* **Yang saya ubah / perbaiki / tolak:**  memperbaiki bagian README yang tidak sesuai programmu

* **Cara saya memastikan jawaban benar:** membaca README dan memastikan fitur yang ditulis memang ada di program\]

### 3. 16 November 2026 - Pengembangan Fitur Kasir, Penyimpanan Database

### **Tool:** Gemini (Google)

* **Tujuan:** Mengembangkan aplikasi kasir berbasis Tkinter & SQLite dengan fitur manajemen stok, pencatatan transaksi permanen ke database.

* **Prompt yang saya tulis:**

  > trus itu cara nambah stoknya gimana?
  >
  >  cara agar bisa habis transaksi, transaksinya tersimpan pada database

* **Jawaban AI (ringkas):** Gemini membuatkan dan memperbarui struktur kode Python (`app_kasir.py` / `main.py`) menggunakan `tkinter`, `sqlite3`, dan `pyserial`. Fitur yang dibuat meliputi:

  1. Window `Toplevel` untuk tambah/kelola stok produk secara *real-time*.

  2. Pembuatan tabel SQLite `transaksi` dan `transaksi_detail` untuk menyimpan riwayat belanja permanen (beserta fitur `commit()` / `rollback()`).

  3. Window modal untuk melihat daftar riwayat transaksi tersimpan.

* **Cara saya memastikan jawaban benar:** Menghapus file `toko_mallcell.db` lama agar data awal toko kelontong terbuat ulang, menjalankan program Python, mencoba menambah stok produk, melakukan transaksi checkout, dan menguji perubahan mode tampilan serta melihat isi tabel riwayat.

* **Yang saya pelajari:**

  1. Menggunakan SQL parameterized query `?` untuk keamanan data.

  2. Penggunaan `cursor.lastrowid` untuk mengambil ID transaksi utama yang baru dibuat sebelum memasukkan detail item belanja.

## PERNYATAAN

Saya menyatakan catatan di atas benar dan saya memahami seluruh kode yang saya kumpulkan.

\[AHMAD HIKMAL FAUZI SHOBIH\]
