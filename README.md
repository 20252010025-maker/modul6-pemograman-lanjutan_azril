# Modul 6 - Pemrograman Berbasis Fungsional dan OOP

Repository ini berisi contoh program Python untuk Modul 6 mata kuliah Pemrograman Dasar Lanjutan. Materi yang dipelajari meliputi pemrograman prosedural, pemrograman fungsional, dan pemrograman berorientasi objek (OOP).

## Daftar File

| File | Pembahasan |
| --- | --- |
| `Prosedural.py` | Menghitung luas segitiga dengan pendekatan prosedural. |
| `Fungsional.py` | Menggunakan fungsi terpisah untuk mengambil input dan menghitung luas segitiga. |
| `OOP.py` | Membuat objek segitiga dengan kelas `Segitiga` dan metode `get_luas()`. |
| `ProgramManajemenKaryawan.py` | Mengelola data karyawan menggunakan kelas `Karyawan` dan menghitung total gaji berdasarkan performa. |

## Pengertian Singkat

- **Pemrograman Prosedural:** Program disusun dari kumpulan instruksi atau prosedur.
- **Pemrograman Fungsional:** Logika dibagi menjadi fungsi-fungsi yang dapat digunakan kembali.
- **Pemrograman Berorientasi Objek (OOP):** Data dan fungsi dikelompokkan menjadi objek dengan kelas sebagai cetakannya.

## Persyaratan

- Python 3
- Terminal atau Command Prompt
- Text editor, misalnya Visual Studio Code

## Cara Menjalankan Program

1. Buka terminal atau Command Prompt.
2. Masuk ke folder proyek:

```bash
cd "Modul6_Azril"
```

3. Jalankan salah satu file Python:

```bash
python Prosedural.py
python Fungsional.py
python OOP.py
python ProgramManajemenKaryawan.py
```

## Contoh Penggunaan

### Menghitung Luas Segitiga

Program prosedural, fungsional, dan OOP meminta atau menerima nilai alas dan tinggi. Rumus luas segitiga yang digunakan adalah:

```text
Luas = 1/2 x alas x tinggi
```

Contoh input:

```text
Masukkan alas: 10
Masukkan tinggi: 5
Luas = 25.0
```

### Program Manajemen Karyawan

Program ini meminta:

- Nama karyawan
- Jabatan
- Gaji pokok
- Status performa (`yes` atau `no`)

Jika performa karyawan baik, program menambahkan bonus tahunan sebesar `1000000` ke gaji pokok.
