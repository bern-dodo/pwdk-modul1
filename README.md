# Dodo Hospital — Patient Management System

## 1. Gambaran Umum

Dodo Hospital Patient Management System adalah aplikasi berbasis Python untuk mengelola data pasien melalui operasi **CRUD (Create, Read, Update, Delete)**.

Proyek ini dibuat sebagai Capstone Project Module 1 Purwadhika. Aplikasi menggunakan data dummy pasien yang disimpan dalam file JSON. Tujuan proyek adalah menerapkan dasar-dasar pemrograman Python, penggunaan function, struktur data, pengolahan data, serta logika program dalam sebuah studi kasus.

> **Catatan:** Dodo Hospital merupakan rumah sakit fiktif dan seluruh data pasien yang digunakan adalah data dummy untuk keperluan pembelajaran.

## 2. Tujuan Proyek

- Menerapkan konsep dasar Python dalam sebuah aplikasi sederhana.
- Menggunakan function untuk memisahkan proses dan tanggung jawab program.
- Menggunakan collection data types untuk menyimpan dan mengolah data.
- Menerapkan proses Create, Read, Update, dan Delete pada data pasien.
- Menggunakan file JSON sebagai media penyimpanan data.
- Membangun alur aplikasi yang mudah dipahami dan diuji.

## 3. Ruang Lingkup Fitur

Aplikasi dirancang memiliki menu utama berikut:

| Menu | Fitur | Deskripsi |
|---|---|---|
| 1 | Read | Mencari dan menampilkan data pasien. |
| 2 | Create | Menambahkan data pasien baru. |
| 3 | Update | Mengubah informasi pasien yang sudah terdaftar. |
| 4 | Delete | Menghapus data pasien setelah konfirmasi. |
| 5 | Exit | Mengakhiri aplikasi. |

Setiap submenu CRUD menyediakan pilihan untuk kembali ke Main Menu.

### 3.1 Read — Lihat Data Pasien

- Pencarian satu pasien dapat dilakukan menggunakan salah satu kombinasi: PRN dan tanggal lahir; atau nama lengkap dan tanggal lahir.
- Jika pencarian berdasarkan nama lengkap dan tanggal lahir menghasilkan lebih dari satu pasien, seluruh hasil yang cocok ditampilkan dalam tabel. PRN digunakan untuk membedakan pasien.
- Fitur untuk menampilkan seluruh data pasien hanya dapat diakses oleh Super Admin melalui autentikasi.
- Jika data tidak ditemukan, aplikasi menampilkan pesan yang sesuai.

### 3.2 Create — Tambah Pasien

- Petugas memasukkan data pasien sesuai field yang tersedia.
- PRN dibuat otomatis oleh sistem dengan format `DH-[YYYY]-[nomor urut]`, contohnya `DH-2026-0001`.
- PRN harus unik dan tidak boleh digunakan oleh pasien lain.
- Nama lengkap dan tanggal lahir yang sama tetap diperbolehkan untuk pasien yang berbeda.
- Ketentuan poliklinik:
  - **Anak:** pasien harus berusia di bawah 18 tahun.
  - **Kandungan / Obgyn:** jenis kelamin pasien harus Perempuan.
  - **Mata dan Ortopedi:** tidak memiliki batasan usia atau jenis kelamin khusus dalam rancangan proyek ini.

### 3.3 Update — Ubah Data Pasien

- Pasien dicari menggunakan PRN dan tanggal lahir, atau nama lengkap dan tanggal lahir.
- Jika nama lengkap dan tanggal lahir menghasilkan beberapa kecocokan, seluruh hasil ditampilkan dan petugas memilih pasien yang benar berdasarkan PRN.
- PRN tidak dapat diubah dan tetap melekat pada pasien yang sama.
- Nama lengkap dan tanggal lahir boleh sama dengan data pasien lain.
- Jika perubahan menghasilkan kondisi berikut, aplikasi menampilkan peringatan dan meminta konfirmasi petugas:
  - Poliklinik Anak dengan usia pasien 18 tahun atau lebih.
  - Poliklinik Kandungan / Obgyn dengan jenis kelamin selain Perempuan.
- Perubahan disimpan hanya setelah petugas mengonfirmasi.

### 3.4 Delete — Hapus Data Pasien

- Pasien harus dicari terlebih dahulu menggunakan PRN dan tanggal lahir, atau nama lengkap dan tanggal lahir.
- Jika terdapat beberapa hasil pencarian, petugas memilih pasien yang benar berdasarkan PRN.
- Penghapusan memerlukan konfirmasi.
- PRN yang pernah digunakan, termasuk PRN dari pasien yang sudah dihapus, tidak boleh digunakan kembali untuk pasien baru.

## 4. Struktur Data Pasien

Data pasien disimpan dalam `patients.json`. Setiap record pasien memiliki field berikut:

| Field | Keterangan |
|---|---|
| `prn` | Patient Registration Number, identitas unik pasien. |
| `nama_lengkap` | Nama lengkap pasien. |
| `tanggal_lahir` | Tanggal lahir pasien. |
| `jenis_kelamin` | Jenis kelamin pasien. |
| `alamat` | Alamat pasien. |
| `tanggal_kunjungan_terakhir` | Tanggal kunjungan terakhir pasien. |
| `poliklinik` | Poliklinik tujuan pasien. |

PRN merupakan identitas unik dan tidak boleh digunakan ulang. Karena itu, implementasi fitur Delete perlu mempertahankan catatan PRN yang sudah pernah digunakan, meskipun record pasiennya dihapus.

## 5. Ketentuan Teknis Capstone

Proyek ini mengikuti ruang lingkup pembelajaran Module 1 dengan ketentuan utama:

- Menggunakan bahasa pemrograman **Python**.
- Menggunakan regular Python functions untuk menjalankan proses CRUD.
- Menggunakan collection data types untuk menyimpan dan mengolah dummy data.
- Setiap record memiliki minimal **5 field**, termasuk sebuah ID unik.
- Mengimplementasikan seluruh operasi **Create, Read, Update, dan Delete**.
- Menggunakan data dummy untuk pengujian.
- Menyelesaikan proyek dalam waktu **7 hari kerja**.
- Menyimpan dan mengumpulkan proyek melalui GitHub serta mengisi Google Form submission sesuai instruksi kelas.

Implementasi harus tetap sesuai materi dan ketentuan tugas yang diberikan pengajar.

## 6. Ketentuan Presentasi dan Penilaian

Presentasi Capstone memiliki durasi **10 menit**. Peserta perlu dapat menjelaskan alur program, fungsi-fungsi yang dibuat, struktur data, serta menunjukkan bahwa fitur CRUD berjalan.

| Komponen | Bobot |
|---|---:|
| Presentasi dan Q&A | 50 |
| Create | 10 |
| Read | 10 |
| Update | 20 |
| Delete | 10 |
| **Total** | **100** |

Peserta diharapkan memahami kode yang dikumpulkan dan mampu menjelaskan keputusan serta logika implementasinya. Pastikan penggunaan bantuan eksternal, termasuk AI, mengikuti kebijakan akademik dan instruksi pengajar.

## 7. Struktur Repository

Struktur repository proyek:

```text
pwdk-modul1/
├── README.md
├── dodo_capstone_testing.ipynb
├── patients.json
└── flowcharts/
    ├── 0_main_menu.drawio
    ├── 1_read.drawio
    ├── 2_create.drawio
    ├── 3_update.drawio
    └── 4_delete.drawio
```

Keterangan:
- `README.md`: dokumentasi gambaran umum, ruang lingkup, dan ketentuan proyek.
- `patients.json`: data dummy pasien.
- `dodo_capstone_testing.ipynb`: notebook untuk eksperimen atau pengujian.
- `flowcharts/`: diagram alur Main Menu dan setiap fitur CRUD.

File implementasi aplikasi utama akan ditambahkan setelah tahap perancangan dan validasi alur selesai.

## 8. Status Pengembangan

Dokumentasi dan flowchart menjadi acuan perancangan sebelum implementasi program utama. Status file dan fitur dapat diperbarui seiring proses pengerjaan Capstone.

---

**Project:** Dodo Hospital — Patient Management System  
**Program:** Purwadhika — Module 1 Capstone  
**Language:** Python  
**Data Storage:** JSON
