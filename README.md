# Lab10Web

# LAPORAN PRAKTIKUM 10
# PHP OOP DAN FRAMEWORK MODULAR

## Identitas Mahasiswa

- **Nama:** Isnaini
- **NIM:** 312510380
- **Program Studi:** Teknik Informatika
- **Mata Kuliah:** Pemrograman Web

---

## 1. Tujuan Praktikum

Praktikum ini bertujuan untuk mempelajari konsep Object Oriented Programming (OOP) menggunakan PHP dan memahami pembuatan aplikasi web dengan struktur framework modular.

Adapun tujuan praktikum ini adalah:

1. Memahami konsep class dan object pada PHP.
2. Memahami penggunaan property, method, dan constructor.
3. Menerapkan konsep encapsulation.
4. Membuat form input menggunakan PHP.
5. Menghubungkan PHP dengan database MySQL.
6. Menerapkan operasi CRUD (Create, Read, Update, Delete).
7. Membuat aplikasi menggunakan struktur modular.
8. Memahami penggunaan routing, template, dan CSS.

## 2. Alat dan Bahan

Software yang digunakan dalam praktikum:

- Visual Studio Code
- XAMPP
- PHP
- MySQL
- phpMyAdmin
- Google Chrome

## 3. Langkah-Langkah Praktikum

### A. Membuat Class dan Object

Pada tahap pertama, dibuat program PHP untuk memahami konsep dasar Object Oriented Programming (OOP).

File yang dibuat adalah `mobil.php`.

Di dalam file tersebut dibuat class `Mobil` dengan property merek, warna, dan harga. Kemudian dibuat beberapa object mobil menggunakan class tersebut.

Program juga menggunakan method untuk menampilkan informasi mobil dan mengubah warna mobil.

**Hasil Praktikum:**

Program berhasil menampilkan informasi beberapa mobil, yaitu BMW berwarna biru, BMW berwarna merah, dan Toyota berwarna hijau.

**Dokumentasi:**

![class](ss/1foto.png)

---

### B. Membuat Class Mahasiswa

Pada tahap ini dibuat class `Mahasiswa` menggunakan konsep OOP.

File yang dibuat adalah `mahasiswa.php`.

Class Mahasiswa memiliki beberapa property, yaitu:
- NIM
- Nama
- Program Studi

Property dibuat menggunakan akses `private` untuk menerapkan konsep encapsulation.

Kemudian dibuat constructor untuk mengisi data mahasiswa, method `tampilkanData()` untuk menampilkan informasi mahasiswa, dan method `ubahProgramStudi()` untuk mengubah program studi.

**Hasil Praktikum:**

Program berhasil menampilkan data tiga mahasiswa, yaitu Andi, Budi, dan Citra.

**Dokumentasi:**

Tambahkan screenshot hasil output `mahasiswa.php`.

---

### C. Membuat Class Form Input

Pada tahap ini dibuat class Form untuk menghasilkan elemen formulir HTML menggunakan PHP.

File yang dibuat:
- `class/Form.php`
- `form_input.php`

Class Form memiliki fungsi untuk menambahkan beberapa jenis input, seperti:

1. Text
2. Textarea
3. Select
4. Radio
5. Checkbox
6. Password

Selain itu, digunakan fungsi `htmlspecialchars()` untuk membantu mengamankan tampilan data yang dimasukkan pengguna.

**Hasil Praktikum:**

Form input berhasil ditampilkan di browser dengan beberapa jenis kolom input, seperti nama lengkap, email, password, jenis kelamin, agama, hobi, dan alamat.

**Dokumentasi:**

Tambahkan screenshot tampilan form input yang sudah berhasil dibuka di browser.

---

### D. Membuat Database MySQL

Pada tahap ini dilakukan pembuatan database menggunakan phpMyAdmin.

Nama database yang digunakan adalah `latihan_oop`.

Kemudian dibuat tabel `users` dengan struktur:
- id
- nama
- email

Setelah itu dibuat file `config.php` untuk menyimpan konfigurasi koneksi database.

**Hasil Praktikum:**

Database `latihan_oop` dan tabel `users` berhasil dibuat melalui phpMyAdmin.

**Dokumentasi:**

Tambahkan screenshot phpMyAdmin yang memperlihatkan database `latihan_oop` dan tabel `users`.

---

### E. Membuat Class Database

Pada tahap ini dibuat file `class/Database.php`.

Class Database digunakan untuk menghubungkan aplikasi PHP dengan database MySQL.

Beberapa fungsi yang dibuat adalah:

- `query()` untuk menjalankan query SQL.
- `getAllUsers()` untuk mengambil seluruh data pengguna.
- `insertUser()` untuk menambahkan pengguna.
- `deleteUser()` untuk menghapus pengguna.
- `close()` untuk menutup koneksi database.

Selain itu, dilakukan pengujian koneksi menggunakan file `test_koneksi.php`.

**Hasil Praktikum:**

Koneksi database berhasil dilakukan dengan menampilkan pesan:

`Koneksi database berhasil.`

**Dokumentasi:**

Tambahkan screenshot hasil pengujian koneksi database di browser.

---

### F. Membuat CRUD Data Pengguna

Pada tahap ini dibuat beberapa file untuk melakukan pengelolaan data pengguna.

File yang digunakan:
- `tambah_user.php`
- `daftar_user.php`
- `hapus_user.php`

Operasi yang dilakukan:

**1. Create (Tambah Data)**

Membuat form untuk memasukkan nama dan email pengguna ke database.

**2. Read (Tampilkan Data)**

Menampilkan data pengguna yang sudah tersimpan di database dalam bentuk tabel.

**3. Delete (Hapus Data)**

Menghapus data pengguna berdasarkan ID.

**Hasil Praktikum:**

Berhasil menambahkan data pengguna, menampilkan data pengguna, dan menghapus data pengguna melalui aplikasi PHP.

**Dokumentasi:**

Tambahkan screenshot:
- Form tambah pengguna.
- Pesan berhasil menambahkan pengguna.
- Daftar pengguna.
- Pesan berhasil menghapus pengguna.
- Tabel users di phpMyAdmin.

---

### G. Membuat Struktur Framework Modular

Pada tahap ini dibuat struktur folder aplikasi agar kode program lebih terorganisir.

Struktur folder yang digunakan terdiri dari:

- `class` untuk menyimpan class PHP.
- `module` untuk menyimpan halaman aplikasi.
- `template` untuk menyimpan bagian tampilan.
- `assets` untuk menyimpan file pendukung seperti CSS.

Selain itu dibuat file `index.php` sebagai front controller dan `.htaccess` untuk mendukung sistem routing.

**Hasil Praktikum:**

Struktur aplikasi modular berhasil dibuat dan halaman dapat diakses melalui URL routing.

**Dokumentasi:**

Tambahkan screenshot struktur folder proyek di Visual Studio Code.

---

### H. Membuat Modul Artikel

Pada tahap ini dibuat modul artikel yang terhubung dengan database MySQL.

Pertama, dibuat tabel `artikel` di database `latihan_oop`.

Tabel artikel memiliki kolom:
- id
- judul
- isi
- created_at

Kemudian ditambahkan beberapa method pada class Database untuk mengelola artikel, yaitu:

- `getAllArticles()`
- `insertArticle()`
- `getArticleById()`
- `updateArticle()`
- `deleteArticle()`

**Hasil Praktikum:**

Class Database berhasil digunakan untuk mengambil, menambahkan, mengubah, dan menghapus data artikel.

**Dokumentasi:**

Tambahkan screenshot tabel `artikel` pada phpMyAdmin dan kode method artikel pada `Database.php`.

---

### I. Membuat Fitur CRUD Artikel

Pada tahap ini dibuat halaman pengelolaan artikel di dalam folder `module/artikel`.

File yang digunakan:

- `index.php`
- `tambah.php`
- `ubah.php`
- `hapus.php`

Fitur yang dibuat:

**1. Create (Tambah Artikel)**

Pengguna dapat memasukkan judul dan isi artikel melalui form. Data yang disimpan akan masuk ke database MySQL.

**2. Read (Menampilkan Artikel)**

Data artikel ditampilkan dalam bentuk tabel yang berisi nomor, judul, isi, tanggal dibuat, dan aksi.

**3. Update (Mengubah Artikel)**

Pengguna dapat mengubah judul dan isi artikel yang sudah tersimpan. Data akan diperbarui berdasarkan ID artikel.

**4. Delete (Menghapus Artikel)**

Pengguna dapat menghapus artikel berdasarkan ID. Setelah berhasil dihapus, aplikasi akan kembali ke halaman daftar artikel.

**Hasil Praktikum:**

Seluruh fitur CRUD artikel berhasil diuji.

**Dokumentasi:**

Tambahkan screenshot:
- Halaman daftar artikel.
- Form tambah artikel.
- Artikel yang berhasil ditambahkan.
- Form ubah artikel yang sudah terisi.
- Artikel setelah berhasil diubah.
- Halaman daftar artikel setelah data berhasil dihapus.

---

### J. Membuat Template Aplikasi

Pada tahap ini dibuat template untuk memisahkan bagian tampilan aplikasi.

File yang dibuat:
- `template/header.php`
- `template/sidebar.php`
- `template/footer.php`

Header digunakan untuk menampilkan bagian atas aplikasi.

Sidebar digunakan untuk menampilkan menu navigasi, yaitu Daftar Artikel dan Tambah Artikel.

Footer digunakan untuk menampilkan bagian bawah aplikasi.

**Hasil Praktikum:**

Template berhasil ditampilkan dan digunakan pada halaman aplikasi modular.

**Dokumentasi:**

Tambahkan screenshot tampilan aplikasi yang memperlihatkan header, sidebar, area konten, dan footer.

---

### K. Membuat Tampilan Menggunakan CSS

Pada tahap ini dibuat folder `assets/css` dan file `style.css`.

CSS digunakan untuk memperbaiki tampilan aplikasi agar lebih rapi dan mudah digunakan.

Pengaturan tampilan meliputi:
- Warna header.
- Warna navigasi sidebar.
- Tata letak konten.
- Tampilan tabel.
- Tampilan form.
- Tampilan tombol.
- Tampilan footer.

Kemudian file CSS dihubungkan melalui `header.php`.

**Hasil Praktikum:**

Tampilan aplikasi berhasil diperbarui dengan warna header dan sidebar biru tua, area konten berwarna putih, serta tabel dan form yang lebih rapi.

**Dokumentasi:**

Tambahkan screenshot tampilan akhir aplikasi setelah CSS diterapkan.

---

### L. Pengujian Routing dan Halaman 404

Pada tahap terakhir dilakukan pengujian sistem routing menggunakan file `index.php` dan `.htaccess`.

Halaman yang diuji:

1. `http://localhost/lab10_php_oop/artikel/index`
2. `http://localhost/lab10_php_oop/artikel/tambah`
3. `http://localhost/lab10_php_oop/artikel/ubah`
4. `http://localhost/lab10_php_oop/artikel/tidakada`

Pengujian dilakukan untuk memastikan setiap URL dapat diarahkan ke halaman yang sesuai.

Ketika membuka halaman yang tidak tersedia, aplikasi berhasil menampilkan pesan:

`404 - Modul atau halaman tidak ditemukan`

**Hasil Praktikum:**

Routing berhasil berjalan dan sistem dapat menampilkan halaman 404 ketika alamat halaman tidak ditemukan.

**Dokumentasi:**

Tambahkan screenshot hasil pengujian halaman 404 di browser.

---

## 4. Struktur Folder Proyek

Berikut struktur folder proyek Praktikum 10 yang telah dibuat:

```text
lab10_php_oop/
│
├── assets/
│   └── css/
│       └── style.css
│
├── class/
│   ├── Database.php
│   └── Form.php
│
├── module/
│   └── artikel/
│       ├── index.php
│       ├── tambah.php
│       ├── ubah.php
│       └── hapus.php
│
├── template/
│   ├── header.php
│   ├── sidebar.php
│   └── footer.php
│
├── config.php
├── index.php
├── .htaccess
├── mobil.php
├── mahasiswa.php
├── form_input.php
├── test_koneksi.php
├── tambah_user.php
├── daftar_user.php
└── hapus_user.php
```

## 5. Hasil Pengujian Praktikum

Berdasarkan praktikum yang telah dilakukan, diperoleh hasil sebagai berikut:

| No. | Pengujian | Hasil |
|---|---|---|
| 1 | Class dan Object Mobil | Berhasil |
| 2 | Class Mahasiswa | Berhasil |
| 3 | Form Input | Berhasil |
| 4 | Koneksi Database | Berhasil |
| 5 | Tambah Data Pengguna | Berhasil |
| 6 | Tampilkan Data Pengguna | Berhasil |
| 7 | Hapus Data Pengguna | Berhasil |
| 8 | Tampilkan Artikel | Berhasil |
| 9 | Tambah Artikel | Berhasil |
| 10 | Ubah Artikel | Berhasil |
| 11 | Hapus Artikel | Berhasil |
| 12 | Template Aplikasi | Berhasil |
| 13 | Tampilan CSS | Berhasil |
| 14 | Routing dan 404 | Berhasil |

## 6. Kesimpulan

Berdasarkan kegiatan Praktikum 10, saya telah mempelajari penerapan konsep Object Oriented Programming (OOP) menggunakan PHP, mulai dari pembuatan class dan object hingga penggunaan constructor, property, dan method.

Saya juga berhasil membuat form input, menghubungkan aplikasi dengan database MySQL, serta menerapkan operasi CRUD untuk mengelola data pengguna dan artikel.

Selain itu, saya berhasil membuat aplikasi dengan struktur framework modular menggunakan template, routing, dan CSS. Melalui praktikum ini, saya memperoleh pemahaman mengenai cara membangun aplikasi web sederhana menggunakan PHP dan MySQL dengan struktur kode yang lebih terorganisir.
