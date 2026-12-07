# Product Requirements Document (PRD)
**Sistem Informasi & Publikasi Edukasi Kesehatan (Unit Promkes) — Dinas Kesehatan Kabupaten Ende**
* **Arsitektur Sistem:** Laravel Monolith (Blade Frontend + Controller Backend + MySQL + Laravel Sanctum API)
* **Versi Dokumen:** 1.0 (MVP)
* **PIC:** Project Manager & System Analyst

---

## 1. Latar Belakang
Seksi Promosi Kesehatan (Promkes) Dinas Kesehatan Kabupaten Ende berperan penting dalam menyebarluaskan edukasi kesehatan, infografis pencegahan penyakit, dan jadwal penyuluhan kepada masyarakat. Untuk mendukung keterbukaan informasi dan kecepatan akses publik, dibutuhkan sistem publikasi digital yang terstruktur dengan arsitektur Laravel Monolith serta dilengkapi mekanisme validasi berjenjang sebelum informasi ditayangkan.

## 2. Masalah Aktual
* Penyampaian informasi dan materi edukasi kesehatan dari Seksi Promkes kepada masyarakat masih belum terpusat secara digital sehingga akses informasi sering terlambat.
* Belum adanya alur persetujuan (*sign-off*) digital yang terdokumentasi untuk memastikan setiap materi yang akan dipublikasikan bebas dari data medis sensitif atau pribadi pasien.

## 3. Tujuan Proyek (Objectives)
* Menyediakan platform web terpusat berbasis Laravel Monolith bagi Seksi Promkes Dinkes Ende untuk mengelola dan mempublikasikan konten edukasi kesehatan masyarakat.
* Menerapkan sistem kontrol kualitas dan validasi berjenjang (*review & sign-off*) sebelum informasi ditayangkan ke publik.
* Menyediakan rekapitulasi data publikasi secara *real-time* untuk memantau kinerja penyebaran informasi kesehatan.

## 4. Daftar Fitur Utama (MVP Scope)
* **`FEAT-01` Autentikasi & Multi-Role:** Sistem login dengan pembagian hak akses antara Admin/Pembimbing (validasi & persetujuan tayang) dan Staff Promkes (penginputan & revisi draf konten).
* **`FEAT-02` Master Data & Manajemen Konten Edukasi (CRUD):** Fitur CRUD (Tambah, Lihat, Ubah, Hapus) untuk pengelolaan Kategori Program Kesehatan, Konten Artikel/Infografis, dan Jadwal Penyuluhan yang saling berelasi, dilengkapi validasi *Form Request* dan unggah gambar/poster.
* **`FEAT-03` Modul Validasi & Persetujuan Publikasi:** Alur status konten (`Draft` $\rightarrow$ `Pending Review` $\rightarrow$ `Revisi` / `Published`) untuk memastikan konten lolos pengecekan data sensitif dan disetujui pembimbing sebelum tampil di halaman publik.
* **`FEAT-04` Dashboard Rekapitulasi:** Halaman ringkasan statistik jumlah konten berdasarkan kategori program, status persetujuan, dan total informasi yang telah tayang.
* **`FEAT-05` Integrasi REST API:** Penyediaan *endpoint* API menggunakan Laravel Sanctum untuk menyalurkan data publikasi edukasi kesehatan yang berstatus `Published`.

## 5. Batasan Proyek (Out of Scope)
* Sistem tidak mengelola, menyimpan, maupun mempublikasikan data rekam medis elektronik dan identitas pribadi pasien.
* Sistem tidak mencakup layanan pendaftaran pasien puskesmas/rumah sakit, transaksi keuangan, maupun fitur kasir (*Point of Sale*).
* Ruang lingkup sistem dikunci khusus pada layanan informasi publik Seksi Promosi Kesehatan (Promkes) dan tidak mencakup bidang pelayanan medis atau farmasi lainnya.
