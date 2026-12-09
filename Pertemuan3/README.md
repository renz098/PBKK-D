# Tugas Pertemuan 3 - Calculator Sederhana

Aplikasi ini adalah **Calculator Sederhana**, kalkulator desktop berbasis **Windows Forms** menggunakan C# dan .NET 10. Project ini memenuhi studi kasus praktikum NET Programming dan menambahkan pengembangan sederhana dari bagian tantangan pada panduan.

Nama : Haenu Narendra Ramadhani
NRP : 5025231272


## Fitur

- Penjumlahan, pengurangan, perkalian, dan pembagian.
- Bilangan desimal dengan tombol `.`.
- Scientific calculator sederhana: `sin`, `cos`, `tan`, `sqrt`, kuadrat `x²`, dan perubahan tanda `±`.
- Persentase sederhana melalui tombol `%`.
- Clear (`C`) dan hapus satu karakter (`Back`).
- Riwayat maksimal delapan perhitungan melalui tombol `HISTORY`.
- Validasi pembagian dengan nol.
- Dukungan keyboard untuk angka, numpad, operator, `Enter`, `Escape`, `Backspace`, dan tombol desimal.
- Status kecil pada form untuk memberi umpan balik tanpa mengganggu pengguna.

## Konsep yang Digunakan

1. `Form1.Designer.cs` menyiapkan komponen form, warna, layout grid, display, dan label status.
2. `Form1.cs` menangani event tombol, input keyboard, penyimpanan operand pertama, operator, dan perhitungan.
3. `decimal` digunakan agar operasi desimal lebih tepat dibandingkan `double` untuk kasus kalkulator dasar.
4. `switch expression` pada method `Calculate` memilih operasi berdasarkan operator yang sedang aktif.
5. Fungsi scientific menggunakan class `Math`; `sin`, `cos`, dan `tan` menerima sudut dalam derajat agar mudah digunakan.
6. `TryParse` memvalidasi input display sebelum perhitungan.
7. `DivideByZeroException` ditangani sehingga aplikasi tetap berjalan ketika pembagi bernilai nol.

