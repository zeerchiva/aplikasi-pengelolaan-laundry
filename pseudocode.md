# Pseudocode Aplikasi Pengelolaan Laundry

*Kelompok:* 1  
*Kelas:* BS1IT-50-REG-04  
*Program Studi:* S1 Teknologi Informasi

## Deskripsi Program

Aplikasi ini digunakan untuk menghitung biaya laundry berdasarkan berat pakaian, jenis layanan, jenis pakaian, diskon, dan biaya tambahan.

## Pseudocode

text
Program AplikasiPengelolaanLaundry

Kamus
    i, j, jumlahTransaksi, jumlahJenis : integer
    nama, layanan, jenisPakaian : string
    tambahan, jenisTambahan : string
    valid : boolean

    berat, totalBerat : real
    tarif, biayaJenis : real
    subtotal, diskon : real
    biayaTambahan, totalBayar : real

    daftarNama[100] : string
    daftarTotal[100] : real

Algoritma

    output("Masukkan jumlah transaksi: ")
    input(jumlahTransaksi)

    for i <- 1 ; i <= jumlahTransaksi ; i++ do

        output("Nama pelanggan: ")
        input(nama)

        output("Pilih layanan (Reguler/Ekspres): ")
        input(layanan)

        valid <- false

        while valid == false do
            if layanan == "Reguler" then
                tarif <- 7000
                valid <- true
            else if layanan == "Ekspres" then
                tarif <- 10000
                valid <- true
            else
                output("Layanan tidak valid, masukkan kembali: ")
                input(layanan)
            endif
        endwhile

        output("Jumlah jenis pakaian: ")
        input(jumlahJenis)

        subtotal <- 0
        totalBerat <- 0
        biayaTambahan <- 0

        for j <- 1 ; j <= jumlahJenis ; j++ do

            output("Jenis pakaian (Biasa/Delicate/Khusus): ")
            input(jenisPakaian)

            output("Berat pakaian (kg): ")
            input(berat)

            if jenisPakaian == "Biasa" then
                biayaJenis <- 0
            else if jenisPakaian == "Delicate" then
                biayaJenis <- 3000
            else if jenisPakaian == "Khusus" then
                biayaJenis <- 5000
            else
                biayaJenis <- 0
                output("Jenis pakaian tidak valid")
            endif

            subtotal <- subtotal + (berat * tarif) + (berat * biayaJenis)

            totalBerat <- totalBerat + berat

        endfor

        output("Gunakan biaya tambahan? (Y/N): ")
        input(tambahan)

        if tambahan == "Y" then

            output("Pilih tambahan (Pewangi/Noda): ")
            input(jenisTambahan)

            if jenisTambahan == "Pewangi" then
                biayaTambahan <- 5000
            else if jenisTambahan == "Noda" then
                biayaTambahan <- 10000
            else
                output("Jenis tambahan tidak valid")
                biayaTambahan <- 0
            endif

        else
            biayaTambahan <- 0
        endif

        if totalBerat >= 5 then
            diskon <- subtotal * 10 / 100
        else
            diskon <- 0
        endif

        totalBayar <- subtotal + biayaTambahan - diskon

        daftarNama[i] <- nama
        daftarTotal[i] <- totalBayar

        output("Nama pelanggan: ", nama)
        output("Total berat: ", totalBerat)
        output("Subtotal: ", subtotal)
        output("Biaya tambahan: ", biayaTambahan)
        output("Diskon: ", diskon)
        output("Total pembayaran: ", totalBayar)

    endfor

    output("DAFTAR TRANSAKSI LAUNDRY")

    for i <- 1 ; i <= jumlahTransaksi ; i++ do
        output(daftarNama[i])
        output(daftarTotal[i])
    endfor

endprogram


## Keterangan Tarif

| Komponen | Tarif |
|---|---:|
| Reguler | Rp7.000/kg |
| Ekspres | Rp10.000/kg |
| Pakaian biasa | Rp0/kg tambahan |
| Delicate | Rp3.000/kg tambahan |
| Khusus | Rp5.000/kg tambahan |
| Pewangi | Rp5.000 |
| Penghilangan noda | Rp10.000 |
| Diskon minimal 5 kg | 10%
