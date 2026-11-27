# Analisis Performa Operasional dan Risiko Kredit Bank Digital Sakumaya

Proyek analisis data *end-to-end* yang membedah **13.300 baris rekaman operasional** bank digital **Sakumaya** periode Januari 2022 hingga Februari 2025. Proyek ini mencakup proses pembersihan data lintas tabel di **Microsoft Excel** serta perancangan dashboard interaktif empat halaman di **Google Looker Studio**.

---

## Permasalahan Bisnis

Manajemen Sakumaya menghadapi empat pertanyaan strategis utama:
1. **Akuisisi & Verifikasi KYC:** Seberapa besar kontribusi jalur `Referral` dibanding `Direct`, dan berapa banyak calon nasabah yang tertahan sebelum verifikasi selesai?
2. **Pertumbuhan Transaksi (GMV):** Bagaimana tren volume transaksi bersih tahunan dan kanal apa yang menopang aktivitas belanja nasabah?
3. **Audit Dana Kelolaan (AUM):** Apakah tingkatan keanggotaan (`Basic`, `Silver`, `Gold`, `Platinum`) sudah selaras dengan nominal saldo simpanan nasabah?
4. **Profil Risiko Kredit Macet (NPL):** Produk pinjaman dan karakteristik debitur mana yang memicu rasio gagal bayar tertinggi?

---

## Struktur Dataset

Dataset terdiri dari 5 tabel relasional yang tersimpan dalam folder `data/raw/` (data mentah) dan `data/cleaned/` (data siap analisis):

| Nama Tabel | Jumlah Baris | Deskripsi Data |
| :--- | :---: | :--- |
| `customers` | 1.000 | Profil demografi nasabah, status verifikasi KYC, dan kode referral |
| `accounts` | 1.200 | Jenis rekening (`Tabungan`, `Deposito`, `Bisnis`), tier keanggotaan, saldo, dan status aktif |
| `transactions` | 10.000 | Riwayat transaksi, nominal (IDR), kanal transaksi, kategori merchant, dan status |
| `loans` | 300 | Portofolio pinjaman, plafon, sisa pokok, suku bunga, tenor, dan status pembayaran |
| `cards` | 800 | Kepemilikan kartu debit/kredit, limit kredit, dan status pemblokiran kartu |
| **Total** | **13.300** | **Rekaman operasional lintas 5 tabel** |

---

## Pengolahan Data di Microsoft Excel

Sebelum masuk ke tahap visualisasi, saya melakukan empat tahap pemrosesan pada folder `data/cleaned/`:
* **Standardisasi Data:** Merapikan penulisan kategori teks, status transaksi, dan mengonversi format persentase suku bunga tahunan agar siap hitung.
* **Integrasi Lintas Tabel:** Menarik informasi profil nasabah, total saldo simpanan, dan jumlah kartu terblokir ke tabel pinjaman memakai fungsi `INDEX-MATCH`, `SUMIFS`, dan `COUNTIFS`.
* **Feature Engineering:** Membuat kolom baru untuk memisahkan jalur akuisisi (`Referral` vs `Direct`), mengklasifikasikan status pinjaman (`Lancar` vs `Macet`), dan menghitung usia debitur saat pencairan dengan rumus `DATEDIF`.
* **Audit Distribusi:** Memvalidasi seluruh metrik awal melalui PivotTable sebelum menghubungkan data ke Google Looker Studio.

---

## Temuan Utama & Rekomendasi Strategis

### 1. Akuisisi & Efektivitas Referral
* **Temuan:** Jalur `Referral` menyumbang **67,5% pendaftar** (675 nasabah) dengan rasio lolos KYC lebih tinggi (**70,67%** vs 68,62% Direct) dan menguasai **70,31% total dana kelolaan** (Rp70,74 miliar). Namun, **300 nasabah (30%)** masih tertahan pada status `Pending`, `Unverified`, dan `Rejected`.
* **Rekomendasi:** Sederhanakan alur unggah dokumen KYC untuk membuka potensi simpanan dari 300 calon nasabah yang tertahan.

### 2. Tren GMV & Perilaku Belanja
* **Temuan:** Transaksi sukses mencatat GMV **Rp81,49 miliar** (9.800 transaksi), tetapi pertumbuhannya stagnan di kisaran Rp25,2 miliar hingga Rp26,4 miliar per tahun pada 2022 sampai 2024. Kanal `Mobile_App` mendominasi **59,59% transaksi**, sedangkan belanja non-transfer (Rp10,44 miliar) didominasi `Shopping` dan `Groceries` yang lebih dari 88% nilainya memakai fasilitas `Credit`.
* **Rekomendasi:** Luncurkan program loyalitas transaksi rutin di aplikasi mobile untuk mendorong pertumbuhan GMV di luar kategori ritel kredit.

### 3. Audit Simpanan per Tier
* **Temuan:** Struktur keanggotaan belum mencerminkan besar simpanan. Tier `Platinum` justru mencatat rata-rata saldo terendah (**Rp59,43 juta**), tertinggal jauh dari `Silver` (**Rp87,66 juta**) dan `Gold` (**Rp84,44 juta**). Selain itu, **150 rekening `Dormant`** menahan dana menganggur sebesar **Rp10,90 miliar**.
* **Rekomendasi:** Evaluasi ulang syarat kenaikan tier `Platinum` berdasarkan minimum saldo serta jalankan kampanye reaktivasi untuk 150 rekening `Dormant`.

### 4. Portofolio Kredit & Risiko NPL
* **Temuan:** Rasio NPL nasional menyentuh **13,33%** (40 dari 300 pinjaman) dengan nilai eksposur macet **Rp1,12 miliar**. Produk `Kredit_Barang` mencatat frekuensi macet tertinggi (**22,00%**), sementara `Modal_Usaha` menanggung kerugian nominal terbesar (**Rp657,11 juta**). Debitur muda usia 20 sampai 24 tahun (NPL **24,44%**), tenor ekstrem 6 bulan (NPL **20,45%**) dan 48 bulan (NPL **17,81%**), serta nasabah dengan riwayat kartu terblokir (NPL hingga **33,33%**) menjadi segmen paling berisiko.
* **Rekomendasi:** Perketat *credit scoring* dan batas plafon pada pengajuan `Kredit_Barang`, debitur berusia di bawah 25 tahun, serta pemohon dengan catatan pemblokiran kartu.

---

## Tautan Dashboard & Diskusi

* **Dashboard Interaktif (Google Looker Studio):** [https://datastudio.google.com/reporting/fe1901ce-7879-4c74-93eb-6077929f9428]
* **Studi Kasus & Diskusi (LinkedIn):** [Tempel Tautan Postingan LinkedIn Kamu di Sini]

---

**Disusun oleh:** Putra Willy Santoso
