# Kasir Pintar - Toko Mallcell

Aplikasi kasir desktop berbasis Python untuk mencatat penjualan, mengelola stok barang, menyimpan riwayat transaksi, dan mencetak struk lewat printer thermal Bluetooth.

Projek akhir semester Mata Pelajaran Pilihan (Pemrograman Python), SMKN 1 Kediri, Program Keahlian TJKT, Tahun Pelajaran 2026/2027.

## Deskripsi

Banyak toko kecil masih mencatat penjualan secara manual sehingga rawan salah hitung dan stok barang tidak terpantau. Kasir Pintar membantu kasir memilih barang, menghitung total dan kembalian otomatis, mengurangi stok setiap ada transaksi, serta menyimpan semua data ke database.

Pengguna: kasir dan pemilik Toko Mallcell.

## Fitur

1. **Katalog produk**: menampilkan kode, nama, harga, dan sisa stok barang.
2. **Keranjang belanja**: menambah barang beserta jumlahnya, menggabungkan barang yang sama, dan menghapus item yang dipilih.
3. **Pembayaran**: menghitung total tagihan dan kembalian, serta menolak pembayaran jika uang kurang.
4. **Manajemen stok**: menambah produk baru atau menambah stok dan memperbarui harga produk yang sudah ada.
5. **Riwayat transaksi**: melihat semua transaksi yang pernah tersimpan.
6. **Cetak struk**: mengirim struk ke printer thermal Bluetooth.
7. **Penanganan input salah**: produk belum dipilih, jumlah bukan angka atau kurang dari 1, jumlah melebihi stok, uang kurang, keranjang kosong, dan kolom stok yang kosong.

## Teknologi

| Teknologi | Kegunaan |
|---|---|
| Python 3 | Bahasa pemrograman |
| tkinter | Tampilan aplikasi (GUI) |
| sqlite3 | Database (bawaan Python) |
| datetime | Waktu transaksi (bawaan Python) |
| pyserial | Komunikasi dengan printer Bluetooth |

## Struktur Folder

```
nama-repository/
├── main.py        # program utama
├── README.md      # dokumentasi projek
├── AI_LOG.md      # catatan penggunaan AI
└── docs/          # flowchart dan screenshot
```

File database `toko_mallcell.db` dibuat otomatis saat program pertama kali dijalankan.

## Cara Menjalankan

1. Pastikan Python 3 sudah terpasang.
2. Pasang library yang dibutuhkan:
   ```
   pip install pyserial
   ```
3. Jalankan program:
   ```
   python main.py
   ```
4. Saat pertama kali dijalankan, program membuat database dan mengisi 5 produk contoh.

### Pengaturan printer (opsional)

Program mengirim struk ke printer lewat port `COM7` dengan baud rate `9600`. Jika printer kamu memakai port lain, ubah nilai `PORT_BLUETOOTH` di fungsi `cetak_ke_bluetooth_thermal` pada `main.py`. Jika printer tidak tersambung, transaksi tetap tersimpan dan program hanya menampilkan peringatan gagal cetak.

## Cara Penggunaan

1. Klik produk pada tabel **Katalog Produk**.
2. Isi **Qty**, lalu klik **+ Masuk**.
3. Ulangi untuk barang lain. Untuk membatalkan, pilih item di keranjang lalu klik **Hapus Item Terpilih**.
4. Isi **Uang Tunai**, lalu klik **PRINT & SIMPAN**.
5. Klik **Stok** untuk menambah produk atau stok, dan **Riwayat** untuk melihat transaksi.

## Struktur Database

| Tabel | Isi |
|---|---|
| `produk` | kode, nama, harga, stok |
| `transaksi` | id_transaksi, tanggal, total_belanja, uang_bayar, uang_kembalian |
| `transaksi_detail` | id_detail, id_transaksi, nama_barang, harga, jumlah, subtotal |

Penyimpanan transaksi memakai `commit` dan `rollback`, sehingga jika terjadi error di tengah proses, tidak ada data yang tersimpan setengah-setengah.

## Keterbatasan

- Port printer masih tertulis tetap di kode (`COM7`).
- Belum ada fitur login kasir.
- Belum ada laporan penjualan harian.
- Belum ada fitur menghapus atau mengedit produk selain lewat menu Stok.

## Pembuat

- Nama: [AHMAD HIKMAL FAUZI SHOBIH]
- Kelas: [XI TKJ 1]
- No. Absen: [02]
- Guru Mata Pelajaran: Dr. Diyah Yustiana, M.Kom
- Sekolah: SMKN 1 Kediri
