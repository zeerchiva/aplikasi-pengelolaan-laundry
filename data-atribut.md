# Data dan Atribut Program

## Aplikasi Pengelolaan Laundry dengan Tarif Berdasarkan Berat dan Jenis Layanan

*Kelompok:* 1  
*Kelas:* BS1IT-50-REG-04  
*Program Studi:* S1 Teknologi Informasi

## 1. Data Masukan (Input)

| No. | Data | Keterangan |
|---|---|---|
| 1 | Nama pelanggan | Nama pemilik laundry |
| 2 | Jenis layanan | Reguler atau Ekspres |
| 3 | Jumlah jenis pakaian | Banyaknya kategori pakaian |
| 4 | Jenis pakaian | Biasa, Delicate, atau Khusus |
| 5 | Berat pakaian | Berat pakaian dalam kilogram |
| 6 | Biaya tambahan | Pewangi atau penghilangan noda |

## 2. Data Keluaran (Output)

| No. | Data | Keterangan |
|---|---|---|
| 1 | Nama pelanggan | Identitas pelanggan |
| 2 | Total berat | Jumlah keseluruhan berat pakaian |
| 3 | Subtotal | Biaya laundry sebelum diskon dan tambahan |
| 4 | Biaya tambahan | Biaya layanan tambahan |
| 5 | Diskon | Potongan harga berdasarkan berat |
| 6 | Total pembayaran | Jumlah akhir yang harus dibayar |

## 3. Atribut dan Variabel Program

| Variabel | Tipe Data | Fungsi |
|---|---|---|
| i, j | integer | Penghitung perulangan |
| jumlahTransaksi | integer | Menyimpan jumlah transaksi |
| jumlahJenis | integer | Menyimpan jumlah jenis pakaian |
| nama | string | Menyimpan nama pelanggan |
| layanan | string | Menyimpan pilihan layanan |
| jenisPakaian | string | Menyimpan kategori pakaian |
| tambahan | string | Menyimpan pilihan biaya tambahan |
| jenisTambahan | string | Menyimpan jenis layanan tambahan |
| valid | boolean | Menandai validitas layanan |
| berat | real | Menyimpan berat pakaian |
| totalBerat | real | Menghitung total berat pakaian |
| tarif | real | Menyimpan tarif laundry per kg |
| biayaJenis | real | Menyimpan biaya tambahan per kg berdasarkan jenis pakaian |
| subtotal | real | Menyimpan biaya sebelum diskon |
| diskon | real | Menyimpan potongan harga |
| biayaTambahan | real | Menyimpan biaya layanan tambahan |
| totalBayar | real | Menyimpan total pembayaran |
| daftarNama | array string | Menyimpan nama pelanggan |
| daftarTotal | array real | Menyimpan total pembayaran pelanggan |

## 4. Ketentuan Tarif

| Komponen | Tarif |
|---|---:|
| Reguler | Rp7.000/kg |
| Ekspres | Rp10.000/kg |
| Pakaian biasa | Rp0/kg tambahan |
| Delicate | Rp3.000/kg tambahan |
| Khusus | Rp5.000/kg tambahan |
| Pewangi | Rp5.000 |
| Penghilangan noda | Rp10.000 |
| Diskon minimal 5 kg | 10% |

## 5. Proses Perhitungan

1. Sistem menerima data nama pelanggan dan jenis layanan.
2. Sistem menentukan tarif berdasarkan layanan yang dipilih.
3. Sistem menerima jenis pakaian dan berat masing-masing kategori.
4. Sistem menghitung subtotal berdasarkan tarif layanan dan jenis pakaian.
5. Sistem menghitung biaya tambahan jika pelanggan memilih layanan tambahan.
6. Sistem memeriksa apakah total berat mencapai 5 kg untuk menentukan diskon.
7. Sistem menghitung total pembayaran.
8. Sistem menyimpan dan menampilkan hasil transaksi.
