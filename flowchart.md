# Flowchart Aplikasi Pengelolaan Laundry

## Diagram Alur Program

```mermaid
flowchart TD
    A([Mulai]) --> B[/Input jumlah transaksi/]
    B --> C[i = 1]
    C --> D{i <= jumlah transaksi?}
    D -- Tidak --> Z([Selesai])
    D -- Ya --> E[/Input nama pelanggan dan layanan/]
    E --> F{Layanan valid?}
    F -- Tidak --> E
    F -- Reguler --> G[Tarif = 7000]
    F -- Ekspres --> H[Tarif = 10000]
    G --> I[Input jumlah jenis pakaian]
    H --> I
    I --> J[j = 1, subtotal = 0, total berat = 0]
    J --> K{j <= jumlah jenis?}
    K -- Ya --> L[/Input jenis pakaian dan berat/]
    L --> M{Jenis pakaian?}
    M -- Biasa --> N[Biaya jenis = 0]
    M -- Delicate --> O[Biaya jenis = 3000]
    M -- Khusus --> P[Biaya jenis = 5000]
    N --> Q[Hitung subtotal dan total berat]
    O --> Q
    P --> Q
    Q --> R[j = j + 1]
    R --> K
    K -- Tidak --> S{Gunakan biaya tambahan?}
    S -- Ya --> T[/Pilih pewangi atau penghilangan noda/]
    S -- Tidak --> W[Biaya tambahan = 0]
    T --> U[Hitung biaya tambahan]
    U --> V{Berat >= 5 kg?}
    W --> V
    V -- Ya --> X[Diskon = 10 persen]
    V -- Tidak --> Y[Diskon = 0]
    X --> AA[Hitung total pembayaran]
    Y --> AA
    AA --> AB[Simpan data transaksi]
    AB --> AC[/Tampilkan tagihan/]
    AC --> AD[i = i + 1]
    AD --> D
    
```

## Penjelasan Flowchart

1. Program dimulai dengan memasukkan jumlah transaksi.
2. Program menerima nama pelanggan dan pilihan layanan.
3. Program menentukan tarif reguler atau ekspres.
4. Program mengulang input jenis pakaian dan berat sesuai jumlah jenis pakaian.
5. Program menghitung subtotal berdasarkan tarif layanan dan jenis pakaian.
6. Program memeriksa pilihan biaya tambahan.
7. Program memeriksa apakah pelanggan mendapatkan diskon berdasarkan total berat.
8. Program menghitung total pembayaran dan menyimpan data transaksi.
9. Program menampilkan tagihan pelanggan dan mengulang proses untuk transaksi berikutnya.
10. Program selesai setelah seluruh transaksi diproses.
