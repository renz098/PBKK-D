# Pertemuan 5 - Student Registration Manager dengan MVVM

**Nama**  : Haenu Narendra Ramadhani  
**NRP**   : 5025231272

Latihan Kelas Minggu 5 ini merupakan kelanjutan langsung dari Meet 4. Aplikasi registrasi mahasiswa dan fitur intinya tetap dipertahankan, kemudian struktur program dipisahkan menggunakan pola **Model-View-ViewModel (MVVM)**. Perubahan ini membuat kode lebih terorganisasi tanpa mengubah hubungan antara form, data mahasiswa, dan operasi CRUD.

## Fokus Pertemuan 5

Fokus utama tugas ini adalah menerapkan MVVM pada aplikasi WPF:

1. **View** berupa `MainWindow.xaml` menampilkan UI dan binding.
2. **ViewModel** mengelola state form, validasi, pencarian, dan command.
3. **Model** mendefinisikan data mahasiswa.
4. **Repository** menjadi lapisan penyimpanan data sementara.
5. **RelayCommand** menghubungkan tombol XAML ke aksi ViewModel tanpa event handler di code-behind.

## Fitur Aplikasi

- Input NIM, nama mahasiswa, program studi, dan jenis kelamin.
- Menampilkan data menggunakan `DataGrid`.
- Menyimpan data mahasiswa.
- Memilih data pada tabel untuk mengisi kembali form.
- Memperbarui data menggunakan tombol `Update`.
- Menghapus data dengan konfirmasi.
- Reset form.
- Pencarian berdasarkan NIM, nama, atau program studi.
- Validasi semua input wajib.
- Counter jumlah mahasiswa.
- UI custom yang dibuat berbeda dari screenshot contoh.

## Penjelasan Struktur MVVM

Meet 5 memisahkan tampilan, data, dan logika menggunakan pola MVVM.

### Model

`Models/Mahasiswa.cs` adalah representasi data mahasiswa yang berisi NIM, nama, program studi, dan jenis kelamin. Model juga menyediakan fungsi pencarian sederhana.

### View

`MainWindow.xaml` berisi tampilan aplikasi seperti `TextBox`, `ComboBox`, `DataGrid`, dan `Button`. Tidak ada logika CRUD di dalam XAML.

### ViewModel

`ViewModels/MahasiswaViewModel.cs` menjadi pusat logika aplikasi. Class ini menangani properti form melalui `INotifyPropertyChanged`, binding data ke `DataGrid`, validasi input, operasi CRUD, pencarian, dan counter.

`ViewModels/RelayCommand.cs` menerapkan `ICommand` sehingga tombol dapat memanggil method ViewModel melalui binding.

### Repository

`Data/MahasiswaRepository.cs` memisahkan operasi koleksi data dari ViewModel. Saat ini penyimpanan masih berada di memory agar tetap sesuai level praktikum. Database SQL dapat ditambahkan kemudian tanpa harus mengubah tampilan.

### Code-behind

`MainWindow.xaml.cs` hanya membuat `MahasiswaRepository` dan menetapkan `MahasiswaViewModel` sebagai `DataContext`. Dengan demikian, code-behind tidak menampung logika bisnis.

## Struktur Project

```text
Pertemuan 5/
├── README.md
└── StudentRegistrationApp/
    ├── App.xaml
    ├── App.xaml.cs
    ├── MainWindow.xaml
    ├── MainWindow.xaml.cs
    ├── Data/
    │   └── MahasiswaRepository.cs
    ├── Models/
    │   └── Mahasiswa.cs
    ├── ViewModels/
    │   ├── MahasiswaViewModel.cs
    │   └── RelayCommand.cs
    └── StudentRegistrationApp.csproj
```

