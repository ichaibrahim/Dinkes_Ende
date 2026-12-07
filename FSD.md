# Functional Specification Document (FSD)
**Sistem Informasi & Publikasi Edukasi Kesehatan (Unit Promkes) — Dinas Kesehatan Kabupaten Ende**
* **Arsitektur Sistem:** Laravel Monolith (Laravel 10/11 + MySQL + Sanctum)
* **Referensi:** Standar MVP Hari 5 (TEMPLATE_FSD.md)

---

## `FEAT-01`: Autentikasi & Manajemen Multi-Role
* **Aktor:** Admin / Pembimbing Dinkes, Staff Promkes.
* **Input & Validasi:**
  * `email`: Wajib diisi, format email valid, terdaftar di database.
  * `password`: Wajib diisi, minimal 8 karakter.
* **Alur Proses:**
  1. Pengguna membuka halaman login dan memasukkan kredensial.
  2. Sistem memverifikasi kecocokan data dan mengecek peran (*role*) pengguna (`admin` atau `staff`).
  3. Jika valid, sistem membuat sesi autentikasi dan mengarahkan pengguna ke halaman dashboard sesuai hak aksesnya.
  4. Jika gagal, sistem menampilkan pesan kesalahan dan menolak akses ke halaman internal.
* **Kriteria Selesai (Acceptance Criteria):**
  * Pengguna dengan peran *Staff* hanya dapat mengakses menu input/edit konten dan tidak bisa mengakses tombol persetujuan publikasi (*Approve*).
  * Pengguna yang belum login otomatis diarahkan kembali ke halaman login jika mencoba mengakses URL dashboard.

---

## `FEAT-02`: Manajemen Master Data & Konten Edukasi (CRUD)
* **Aktor:** Staff Promkes, Admin / Pembimbing Dinkes.
* **Input & Validasi:**
  * **Master Kategori Program:** Nama kategori (wajib, unik, maks. 100 karakter), deskripsi singkat.
  * **Konten Edukasi (Artikel/Infografis):** Judul (wajib, maks. 200 karakter), relasi `kategori_id` (wajib ada di tabel kategori), isi artikel (wajib), unggah file poster/infografis (format `.jpg`/`.png`/`.webp`, ukuran maksimal 2 MB).
  * **Jadwal Penyuluhan:** Nama kegiatan (wajib), tanggal pelaksanaan (wajib, format tanggal valid), lokasi (wajib), narasumber/petugas.
* **Alur Proses:**
  1. Staff memilih menu Master Data (Kategori, Konten Edukasi, atau Jadwal Penyuluhan).
  2. Staff mengisi form tambah atau ubah data, lalu mengunggah poster infografis.
  3. Sistem menjalankan validasi *Form Request*; jika tidak sesuai, pesan error tampil di bawah kolom terkait.
  4. Jika valid, data disimpan ke database dengan status awal `Draft` dan gambar tersimpan di storage.
  5. Pengguna dapat mencari data berdasarkan kata kunci judul/kategori maupun menghapus data yang tidak diperlukan.
* **Kriteria Selesai (Acceptance Criteria):**
  * Seluruh operasi Tambah, Lihat, Ubah, Hapus (CRUD) berjalan lancar pada 3 entitas yang saling berelasi.
  * Unggahan file selain gambar atau melebihi batas ukuran 2 MB otomatis ditolak oleh sistem.

---

## `FEAT-03`: Modul Validasi & Persetujuan Publikasi (Sign-Off)
* **Aktor:** Staff Promkes (pengaju), Admin / Pembimbing Dinkes (penyetuju).
* **Input & Validasi:**
  * `status`: Pilihan perubahan status (`Pending Review`, `Revisi`, `Published`).
  * `catatan_revisi`: Wajib diisi apabila Admin memilih status `Revisi` (maksimal 500 karakter).
  * `checklist_aman_medis`: Konfirmasi bahwa draf bebas dari data rekam medis atau identitas pribadi pasien.
* **Alur Proses:**
  1. Staff Promkes mencentang konfirmasi bebas data sensitif dan menekan tombol "Ajukan Review" pada konten berstatus `Draft`, sehingga status berubah menjadi `Pending Review`.
  2. Admin/Pembimbing membuka daftar antrean `Pending Review` dan memeriksa kesesuaian materi.
  3. Jika layak tayang, Admin klik "Setujui & Publikasikan" $\rightarrow$ status berubah menjadi `Published` dan konten langsung tampil di halaman depan masyarakat.
  4. Jika perlu perbaikan, Admin klik "Kembalikan untuk Revisi" dan mengisi catatan revisi $\rightarrow$ status berubah menjadi `Revisi` agar diperbaiki oleh Staff.
* **Kriteria Selesai (Acceptance Criteria):**
  * Konten berstatus `Draft`, `Pending Review`, atau `Revisi` tidak tampil di halaman publik masyarakat.
  * Hanya konten berstatus `Published` yang dapat diakses secara umum oleh masyarakat.

---

## `FEAT-04`: Dashboard Rekapitulasi Publikasi
* **Aktor:** Admin / Pembimbing Dinkes, Staff Promkes.
* **Input & Validasi:** Filter rentang bulan/tahun atau kategori program kesehatan (opsional).
* **Alur Proses:**
  1. Pengguna membuka halaman utama Dashboard setelah berhasil login.
  2. Sistem menghitung secara otomatis total konten edukasi berdasarkan status (`Draft`, `Pending Review`, `Revisi`, `Published`), total jadwal penyuluhan aktif, serta jumlah konten per kategori program.
  3. Sistem menampilkan data dalam bentuk kartu ringkasan (*summary cards*) dan tabel rekapitulasi.
* **Kriteria Selesai (Acceptance Criteria):**
  * Angka statistik di dashboard langsung berubah secara akurat setiap kali ada penambahan konten baru atau perubahan status publikasi.

---

## `FEAT-05`: Endpoint REST API Publikasi (Laravel Sanctum)
* **Aktor:** Sistem Eksternal / Developer / Aplikasi Mobile.
* **Input & Validasi:** Header `Authorization: Bearer <token>` (Laravel Sanctum) dan parameter query opsional (`?kategori_id=...` atau `?search=...`).
* **Alur Proses:**
  1. Klien mengirimkan permintaan HTTP `GET /api/v1/edukasi-kesehatan` dengan menyertakan token autentikasi Sanctum yang valid.
  2. Sistem memvalidasi token; jika tidak valid, sistem mengembalikan respons HTTP `401 Unauthorized`.
  3. Jika valid, sistem mengambil daftar konten edukasi dan jadwal penyuluhan yang berstatus `Published` saja, lalu mengembalikannya dalam format JSON terstruktur beserta kode status HTTP `200 OK`.
* **Kriteria Selesai (Acceptance Criteria):**
  * Endpoint API berhasil diuji menggunakan Postman/Insomnia dan hanya menampilkan data berstatus `Published` dalam format JSON yang valid.
