# Product Requirements Document (PRD)
## Medical Equipment Inventory Management System — RS Jiwa Menur

| Atribut | Nilai |
|---|---|
| Versi | 0.1 |
| Tanggal | 6 Desember 2026 |
| Status | Draft untuk validasi pengguna dan pengembangan MVP |
| Konteks | Hackathon Hospital Information System — Inventory Module |
| Target pengguna | Petugas IPSRS |
| Bentuk produk | Aplikasi web mandiri, responsif, dengan dukungan PWA (Progressive Web App) |
| Lingkup | Inventaris alat kesehatan dan dokumen kalibrasi, bukan logistik |

## 1. Executive Summary

Produk ini membantu petugas Instalasi Pemeliharaan Sarana Rumah Sakit (IPSRS) mengelola inventaris alat kesehatan dan sertifikat kalibrasi dalam satu sistem. Pada 2025, berdasarkan informasi dari anggota tim, RS Jiwa Menur masih menggunakan Excel untuk pencatatan inventaris dan belum memiliki platform pencatatan inventaris yang terintegrasi.

Produk menyediakan tiga fungsi utama: pengelolaan inventaris digital, identifikasi alat melalui QR code, dan pengelolaan dokumen kalibrasi. Untuk mengurangi pekerjaan manual, produk juga menyediakan migrasi Excel dengan bantuan pemetaan kolom dan validasi data, pengenalan label identitas alat melalui kamera sebagai fungsi lanjutan, serta pencocokan sertifikat kalibrasi dengan profil alat.

Produk beroperasi tanpa ketergantungan pada SIMRS existing. Rumah sakit dapat mengintegrasikan produk melalui API apabila akses dan spesifikasi teknis SIMRS tersedia. Pendekatan ini bertujuan mengurangi hambatan adopsi tanpa mengganti SIMRS secara keseluruhan.

## 2. Problem Definition

### 2.1 Konteks dan bukti awal

| ID | Informasi | Status bukti |
|---|---|---|
| E-01 | Pada 2025, pencatatan inventaris masih menggunakan Excel. | Laporan anggota tim (Ariq), 6 Desember 2026, 13.25 WIB; bukan audit langsung. |
| E-02 | Pada 2025, belum ada platform pencatatan inventaris yang terintegrasi. | Laporan anggota tim (Ariq), 6 Desember 2026, 13.24 WIB. |
| E-03 | Keterbatasan dana diduga menghambat digitalisasi. | Ingatan anggota tim, 6 Desember 2026, 13.36 WIB; belum terkonfirmasi. |
| E-04 | Petugas mungkin perlu mencocokkan alat fisik dengan entri Excel dan mencari sertifikat secara terpisah. | Persona dan empathy map sementara; perlu validasi langsung. |
| E-05 | Produk pembanding seperti SAMRS, ASETIVA, dan SIMPLE telah dibahas sebagai solusi dengan fungsi sejenis. | Competitive research awal dalam diskusi tim; fitur, biaya, dan cakupan implementasi belum diuji secara langsung. |

Informasi E-01 dan E-02 menjelaskan kondisi pada 2025, bukan konfirmasi kondisi operasional pada 2026. Tidak adanya platform inventaris terintegrasi tidak membuktikan bahwa SIMRS tidak menyediakan API atau bahwa integrasi teknis pernah gagal.

### 2.2 Permasalahan pengguna

| ID | Permasalahan | Dampak potensial |
|---|---|---|
| P-01 | Pencatatan dan pembaruan data alat masih menggunakan spreadsheet. | Petugas perlu mencari entri dan memperbarui data secara manual. |
| P-02 | Petugas mungkin perlu mencocokkan alat fisik dengan entri inventaris secara manual. | Waktu identifikasi lebih lama dan risiko memilih entri alat yang salah. |
| P-03 | Sertifikat kalibrasi dapat tersimpan terpisah dari data inventaris. | Petugas memerlukan langkah tambahan untuk menemukan dan mencocokkan sertifikat. |
| P-04 | Proses digitalisasi dapat membutuhkan pembersihan data, pemasangan label, dan biaya implementasi. | Hambatan adopsi sistem baru, terutama jika anggaran terbatas. |
| P-05 | Pemrosesan sertifikat dan pencatatan identitas alat mungkin memerlukan input berulang. | Beban administrasi dan risiko kesalahan input. Ini merupakan hipotesis yang belum tervalidasi. |

### 2.3 Problem statement

Petugas IPSRS membutuhkan cara untuk menemukan, memperbarui, dan menghubungkan data inventaris dengan sertifikat kalibrasi setiap alat secara cepat. Proses tersebut perlu mendukung transisi dari Excel tanpa input ulang seluruh data dan tanpa mewajibkan penggantian SIMRS existing.

### 2.4 Market gap dan peluang produk

Fungsi inventaris digital, QR code, dan penyimpanan sertifikat sudah tersedia pada produk pembanding. Fungsi tersebut adalah kebutuhan dasar, bukan keunggulan unik.

Hipotesis peluang pasar adalah **kesenjangan adopsi**: rumah sakit yang masih menggunakan Excel mungkin memerlukan solusi dengan biaya implementasi rendah, proses migrasi sederhana, dan kemampuan mengurangi pekerjaan administratif.

Keterbatasan dana, kebutuhan otomasi dokumen, dan kebutuhan yang sama di rumah sakit lain harus divalidasi sebelum tim menyatakan adanya market gap yang terbukti. Harga rendah bukan satu-satunya pembeda karena produk inventaris berbiaya rendah juga tersedia.

## 3. User Persona dan Jobs to Be Done

**Rina — Petugas IPSRS (persona ilustratif)**

- Tanggung jawab: mencatat dan memperbarui data alat kesehatan.
- Tujuan: menjaga data alat tetap mutakhir serta menemukan catatan dan sertifikat kalibrasi saat diperlukan.
- Kebiasaan kerja: mencari entri alat di spreadsheet, memeriksa catatan, dan memperbarui informasi.
- Hambatan potensial: pencocokan alat fisik dengan entri data serta penelusuran sertifikat secara terpisah.
- Kebutuhan: membuka profil alat dari QR code, memperbarui profil, dan membuka atau mengunggah sertifikat pada profil yang sama.

Kutipan ilustratif persona: “Kalau saya sedang mengecek satu alat, saya ingin langsung menemukan catatan dan sertifikat kalibrasinya.” Kutipan ini bukan transkrip wawancara langsung.

**Jobs to Be Done (JTBD):** Ketika memeriksa alat kesehatan, petugas ingin menemukan profil unit alat yang tepat dan sertifikat kalibrasinya, agar petugas dapat menyelesaikan pencatatan tanpa mencari data pada beberapa tempat.

Petugas IPSRS menggunakan satu jenis akun. Aplikasi mewajibkan login. Pembagian peran dan pengelolaan akun dari aplikasi tidak termasuk lingkup MVP.

## 4. Product Vision and Value Proposition

**Visi:** Menyediakan sistem inventaris alat kesehatan yang mudah diadopsi oleh rumah sakit yang masih menggunakan spreadsheet.

**Unique Value Proposition (UVP) sementara:** Digitalisasi inventaris tanpa input ulang seluruh data, dengan akses profil alat yang cepat dan pencocokan sertifikat kalibrasi yang dibantu otomatisasi, tanpa mengganti SIMRS existing.

**Positioning:** *Lightweight, integration-ready medical equipment inventory system.*

| Nilai jual yang diusulkan | Mekanisme | Manfaat yang ditargetkan |
|---|---|---|
| Low-cost adoption | Satu aplikasi web responsif; tidak wajib integrasi SIMRS pada tahap awal | Biaya dan kompleksitas adopsi lebih rendah |
| Smart migration | Pemetaan kolom, pemeriksaan data, pembuatan profil per unit dan QR secara massal | Mengurangi input ulang dan mempercepat persiapan |
| Smart identification | QR code; pengenalan nameplate sebagai fitur lanjutan | Mempercepat identifikasi dan registrasi alat |
| Intelligent document management | Upload massal, ekstraksi informasi, dan pencocokan sertifikat | Mengurangi pencarian, input, dan pemasangan dokumen secara manual |

Keunggulan tersebut adalah target produk. Tim belum membuktikan keunikan terhadap seluruh kompetitor atau penghematan aktual pada RS Menur.

## 5. Product Scope dan Prioritas

Produk hanya mempunyai tiga core features. Fungsi diferensiasi merupakan bagian dari ketiga fitur tersebut, bukan modul tambahan.

| Core feature | Fungsi dasar | Diferensiasi yang diusulkan |
|---|---|---|
| F-01 Medical Asset Management | Import Excel, tambah, cari, lihat, dan perbarui profil alat | Smart Inventory Migration |
| F-02 QR-Based Asset Identification | Generate, cetak, dan scan QR code | Nameplate Recognition (P1) |
| F-03 Calibration Document Management | Upload, lihat, unduh, dan simpan riwayat sertifikat | Bulk Upload & Automatic Certificate Matching |

**P0 — MVP:** fungsi dasar ketiga fitur, smart migration, serta prototipe pencocokan sertifikat. Fungsi dasar harus tetap dapat digunakan jika otomatisasi gagal.

**P1 — Setelah P0 stabil:** nameplate recognition, peningkatan kualitas ekstraksi lintas format sertifikat, dan integrasi SIMRS apabila akses tersedia.

**Out of scope:** pengadaan, logistik, manajemen persediaan habis pakai, manajemen perbaikan dan work order, predictive maintenance, billing, rekam medis pasien, dashboard analitik lanjutan, serta penggantian SIMRS secara keseluruhan. Pengingat kalibrasi dan manajemen jadwal tidak termasuk MVP karena belum ada kebutuhan yang tervalidasi pada persona.

## 6. Functional Requirements

### 6.1 F-01 — Medical Asset Management

**User story:** Sebagai petugas IPSRS, saya ingin mengimpor data Excel dan mengelola satu profil untuk setiap unit alat agar saya tidak perlu memasukkan ulang seluruh data inventaris.

| ID | Requirement | Prioritas |
|---|---|---|
| FR-01 | Sistem harus menerima file XLSX dan menampilkan pratinjau data sebelum impor. | P0 |
| FR-02 | Sistem harus memungkinkan pengguna memetakan kolom Excel ke field inventaris. Sistem harus memberikan saran pemetaan jika nama kolom dikenali. | P0 |
| FR-03 | Sistem harus menandai data wajib yang kosong dan format tidak valid. Nomor inventaris yang berulang tidak memblokir impor. Sistem harus memperingatkan petugas setelah impor. | P0 |
| FR-04 | Satu baris XLSX mewakili satu unit fisik. Sistem tidak memecah baris menjadi beberapa profil dan tidak membuat nomor seri pabrik. | P0 |
| FR-05 | Sistem harus membuat ID internal yang unik untuk setiap profil yang berhasil diimpor atau ditambahkan. | P0 |
| FR-06 | Petugas yang sudah login harus dapat menambah, mencari, melihat, memperbarui, dan mengarsipkan profil alat. | P0 |
| FR-07 | Pengguna harus dapat mencari berdasarkan nama alat, ID aset, nomor inventaris, nomor seri, atau ruangan. | P0 |
| FR-08 | Sistem harus menampilkan ringkasan impor: baris tersimpan, baris tidak tersimpan beserta alasannya, dan peringatan yang perlu petugas periksa. | P0 |
| FR-09 | Sistem harus memungkinkan ekspor data inventaris ke XLSX untuk mendukung transisi dan portabilitas data. | P0 |

**Acceptance criteria**

- AC-01: Pengguna dapat memetakan dan mengimpor file contoh XLSX tanpa mengetik ulang seluruh baris.
- AC-02: Sistem tidak menyimpan baris tidak valid secara diam-diam. Pengguna dapat melihat alasan penolakan dan memperbaiki data.
- AC-03: Dua unit dengan nama dan model yang sama mendapat ID internal berbeda. Nomor seri yang kosong tidak menghalangi pembuatan profil jika data wajib lainnya valid.
- AC-04: Unggah ulang file yang sama perlu konfirmasi tambahan. Impor tidak menimpa profil lama. Baris valid dengan nomor inventaris berulang tetap disimpan sebagai profil terpisah. Ringkasan menampilkan peringatan duplikat, baik dalam file maupun terhadap data yang sudah ada.
- AC-05: Perubahan data yang berhasil disimpan tampil pada profil alat yang sama ketika dibuka kembali.
- AC-17: Sistem menyimpan baris dengan lokasi tanpa kecocokan tunggal dan menampilkan peringatan. Lokasi kosong sampai petugas memilihnya dari daftar.
- AC-18: Baris tanpa tanda kondisi atau dengan lebih dari satu tanda tidak disimpan. Ringkasan menunjukkan alasan.
- AC-19: Sistem menyimpan gambar tertanam yang valid sebagai foto alat. Jika gambar tidak dapat dibaca, sistem menyimpan profil tanpa foto dan menampilkan peringatan.

### 6.2 F-02 — QR-Based Asset Identification

**User story:** Sebagai petugas IPSRS, saya ingin memindai QR code pada alat agar saya dapat membuka profil unit alat yang tepat tanpa mencari entri Excel.

| ID | Requirement | Prioritas |
|---|---|---|
| FR-10 | Sistem harus menghasilkan QR code unik untuk setiap ID internal aset. | P0 |
| FR-11 | Pengguna harus dapat mencetak label QR secara individual dan massal. | P0 |
| FR-12 | Pengguna harus dapat membuka profil alat dengan memindai QR melalui kamera smartphone atau scanner web. | P0 |
| FR-13 | Sistem harus menampilkan pesan jika QR tidak dikenal atau profil tidak aktif. Sistem harus menyediakan pencarian manual. | P0 |
| FR-14 | Sistem harus menjaga tautan QR tetap sama jika lokasi, kondisi, atau informasi alat berubah. | P0 |
| FR-15 | Sistem dapat membaca merek, model, dan nomor seri dari foto nameplate serta menyarankan kandidat profil atau mengisi form registrasi. Pengguna harus mengonfirmasi hasilnya. | P1 |

**Acceptance criteria**

- AC-06: Pemindaian QR alat A membuka profil alat A, bukan profil alat lain dengan model yang sama.
- AC-07: QR tetap mengarah pada profil yang sama setelah pengguna mengubah lokasi atau kondisi alat.
- AC-08: QR yang tidak valid tidak membuka profil acak. Pengguna dapat kembali ke pencarian manual.
- AC-09: Pengguna tanpa hak akses tidak dapat membaca informasi privat hanya dengan mengetahui URL dari QR.
- AC-10 (P1): Sistem menampilkan hasil OCR nameplate sebagai saran yang dapat dikoreksi; sistem tidak menyimpan hasil ekstraksi tanpa konfirmasi.

### 6.3 F-03 — Calibration Document Management

**User story:** Sebagai petugas IPSRS, saya ingin membuka dan mengunggah sertifikat pada profil alat yang sama agar saya tidak perlu mencari dokumen di tempat lain.

| ID | Requirement | Prioritas |
|---|---|---|
| FR-16 | Pengguna harus dapat mengunggah sertifikat PDF ke profil alat secara manual. | P0 |
| FR-17 | Pengguna harus dapat melihat, mengunduh, dan mengakses riwayat sertifikat dari profil alat. | P0 |
| FR-18 | Sistem harus menyimpan hubungan antara sertifikat dan ID internal aset. Unggahan baru tidak boleh menghapus riwayat tanpa otorisasi. | P0 |
| FR-19 | Pengguna harus dapat mengunggah beberapa sertifikat PDF sekaligus. | P0 |
| FR-20 | Sistem harus mencoba membaca teks PDF; untuk PDF hasil pemindaian, sistem harus menggunakan OCR jika tersedia. Sistem harus menampilkan hasil ekstraksi yang dapat diperiksa. | P0 |
| FR-21 | Sistem harus menyarankan kandidat profil berdasarkan identitas yang tersedia, terutama nomor seri, nomor inventaris, merek, dan model. | P0 |
| FR-22 | Pengguna harus mengonfirmasi kecocokan dokumen dengan aset sebelum sistem menyimpan hubungan tersebut. | P0 |
| FR-23 | Sistem harus menandai informasi yang tidak lengkap, konflik identitas, atau kecocokan ambigu. Pengguna harus dapat memilih profil secara manual atau menunda pemrosesan. | P0 |
| FR-24 | Sistem harus menyimpan metadata yang telah diperiksa: nomor sertifikat, tanggal kalibrasi, penerbit, dan hasil atau tanggal berikutnya jika tercantum. | P0 |

**Acceptance criteria**

- AC-11: Sertifikat yang berhasil diunggah dapat dibuka dan diunduh dari profil aset yang tepat.
- AC-12: Unggahan sertifikat berikutnya tidak menghilangkan riwayat sertifikat sebelumnya.
- AC-13: Untuk contoh PDF yang memuat nomor seri yang cocok dengan tepat satu aset, sistem menyarankan aset tersebut.
- AC-14: Jika terdapat beberapa kandidat atau informasi tidak cukup, sistem tidak memasang sertifikat secara otomatis.
- AC-15: Jika ekstraksi gagal, pengguna tetap dapat mengunggah dan mengaitkan sertifikat secara manual.
- AC-16: Pengguna dapat mengoreksi metadata dan mengonfirmasi hubungan sebelum penyimpanan final.

**Batas otomasi:** OCR dan pencocokan dokumen tidak membuktikan keaslian sertifikat, hasil kalibrasi, atau kelaikan pakai alat. Sistem hanya membantu administrasi. Petugas tetap bertanggung jawab memeriksa dokumen asli dan mengikuti SOP rumah sakit. Pada MVP, fokus pada satu sertifikat untuk satu unit alat; dokumen multi-alat masuk pemeriksaan manual.

## 7. User Flow

### 7.1 Persiapan awal (initial setup)

```mermaid
flowchart TB
    accTitle: Alur Impor Inventaris XLSX
    accDescr: Pemetaan dan validasi mendahului penyimpanan. Ringkasan membedakan baris yang ditolak dari profil yang tersimpan dengan peringatan.
    unggah([Unggah XLSX]) --> valid_file{File valid?}
    valid_file -->|Tidak| tolak_file([Tampilkan alasan penolakan])
    valid_file -->|Ya| petakan[Petakan kolom dan cocokkan lokasi]
    petakan --> tinjau[Tinjau data dan hasil validasi]
    tinjau -->|Perbaiki data| petakan
    tinjau -->|Konfirmasi impor| file_ulang{File pernah diimpor?}
    file_ulang -->|Tidak| simpan[Simpan hanya baris valid]
    file_ulang -->|Ya| konfirmasi_ulang{Konfirmasi ulang?}
    konfirmasi_ulang -->|Tidak| tinjau
    konfirmasi_ulang -->|Ya| simpan
    simpan --> ringkasan([Tampilkan ringkasan dan peringatan])
```

Setelah impor, petugas dapat mencetak label QR secara massal. Periksa kecocokan label dengan unit alat sebelum menempelkannya.

### 7.2 Penggunaan sehari-hari (daily operation)

```mermaid
flowchart TB
    accTitle: Alur Penggunaan Inventaris
    accDescr: Petugas membuka profil dengan QR atau pencarian. Kamera yang gagal atau QR yang tidak valid mengarah ke pencarian.
    login([Login]) --> metode{Cara membuka profil?}
    metode -->|QR| pindai[Pindai QR]
    metode -->|Manual| cari[Cari dan pilih alat]
    pindai --> qr_valid{QR dikenali dan profil aktif?}
    qr_valid -->|Ya| profil[Buka profil alat]
    qr_valid -->|Tidak atau kamera gagal| cari
    cari --> profil
    profil --> kelola[Kelola profil dan label]
    profil --> sertifikat[[Kelola sertifikat kalibrasi]]
```

Dari daftar inventaris, petugas juga dapat menambah alat, mengimpor dan mengekspor XLSX, serta mencetak label massal. Dari profil, petugas dapat mengedit atau mengarsipkan alat dan mencetak ulang label. Perubahan lokasi atau kondisi tidak mengubah tautan QR.

### 7.3 Pemrosesan sertifikat secara massal

```mermaid
flowchart TB
    accTitle: Alur Pengelolaan Sertifikat Kalibrasi
    accDescr: Sistem hanya mengaitkan PDF ke profil alat setelah petugas mengonfirmasi. Kegagalan ekstraksi tidak memblokir pencocokan manual.
    unggah([Unggah satu atau beberapa PDF]) --> validasi[Validasi dan simpan PDF secara privat]
    validasi -->|PDF tidak valid| tolak([Tampilkan alasan penolakan])
    validasi -->|Unggah dari profil| tinjau[Periksa PDF dan metadata]
    validasi -->|Unggah massal| ekstrak[Ekstrak teks atau gunakan OCR]
    ekstrak -->|Ada saran unik| tinjau
    ekstrak -->|Gagal atau tidak pasti| manual[Pilih profil secara manual atau tunda]
    manual -->|Profil dipilih| tinjau
    manual -->|Tunda| tertunda([Simpan PDF tanpa tautan aset])
    tinjau -->|Konfirmasi profil dan metadata| simpan([Tambahkan sertifikat ke riwayat])
    tinjau -->|Ubah pilihan atau tunda| manual
```

Alur berlaku per PDF. Petugas dapat membuka kembali dokumen yang tertunda. Sertifikat multi-alat masuk pemeriksaan manual dan tidak ditautkan sebagai sertifikat satu unit tanpa verifikasi. Dari profil, petugas dapat melihat dan mengunduh sertifikat yang telah dikonfirmasi.

## 8. Information Architecture

| Halaman | Fungsi utama |
|---|---|
| Login | Autentikasi petugas |
| Inventaris | Daftar alat, pencarian, tambah alat, impor dan ekspor Excel |
| Import Inventaris | Upload, pemetaan kolom, validasi, konfirmasi, ringkasan |
| Profil Alat | Identitas, kondisi, lokasi, edit data, QR, sertifikat dan riwayat |
| Scan QR | Akses profil melalui kamera; pencarian manual sebagai alternatif |
| Kelola Sertifikat | Upload massal, hasil ekstraksi, kandidat aset, konfirmasi |

Pada desktop, prioritaskan tabel inventaris, impor Excel, dan pemrosesan dokumen massal. Pada smartphone, prioritaskan pemindaian QR dan profil alat. Sertifikat tetap dapat diakses dari profil alat tanpa berpindah ke aplikasi lain.

## 9. Data Requirements (Conceptual)

Model logis ini mengikuti [istilah domain](../CONTEXT.md) dan contoh struktur Excel. Satu profil mewakili satu unit fisik.

### 9.1 Asset

| Field | Ketentuan |
|---|---|
| asset_id | Wajib; ID internal unik; tidak berubah |
| inventory_number | Nomor inventaris dari rumah sakit; opsional dan tidak unik |
| serial_number | Nomor seri pabrik; opsional; tidak digunakan sebagai primary key |
| asset_name | Wajib; nama alat |
| brand, model | Jika tersedia |
| location_id | Referensi ke daftar lokasi; wajib untuk entri manual baru. Jika impor tidak menemukan tepat satu lokasi, simpan tanpa lokasi dan tampilkan peringatan. |
| condition | Wajib: Baik (B), Rusak Ringan (RR), atau Rusak Berat (RB). Saat impor, petugas harus mengoreksi baris tanpa tanda atau dengan beberapa tanda. |
| photo_reference | Referensi privat ke satu foto alat; opsional. |
| acquisition_year | Opsional |
| notes | Opsional |
| archived_at | Penanda arsip, jika ada |
| created_at, updated_at | Waktu pembuatan dan pembaruan |

### 9.2 Calibration Certificate

| Field | Ketentuan |
|---|---|
| certificate_id | ID internal unik |
| asset_id | Referensi aset; wajib ketika dokumen telah dikonfirmasi |
| certificate_number | Nomor sertifikat dari penerbit; jika tersedia |
| calibration_date | Tanggal kalibrasi sebagaimana tercantum |
| next_calibration_date | Jika tercantum atau ditetapkan sesuai SOP; tidak diasumsikan otomatis satu tahun |
| issuer | Penyedia jasa kalibrasi |
| stated_result | Hasil yang tercantum pada dokumen, bukan kesimpulan independen sistem |
| file_reference | Referensi file PDF dalam penyimpanan privat |
| matching_status | Pending, confirmed, atau needs_review |
| uploaded_by, uploaded_at | Identitas pengunggah dan waktu unggah |
| confirmed_by, confirmed_at | Identitas pemeriksa dan waktu konfirmasi |

### 9.3 ERD logis

```mermaid
erDiagram
    accTitle: Model Data Inventaris Alat
    accDescr: Profil alat dapat berasal dari impor dan memakai daftar lokasi. Sertifikat belum menunjuk ke profil sebelum petugas mengonfirmasi.

    LOCATION |o..o{ ASSET : "menjadi lokasi"
    INVENTORY_IMPORT |o..o{ ASSET : "membuat"
    USER ||..o{ INVENTORY_IMPORT : "menjalankan"
    USER ||..o{ CALIBRATION_CERTIFICATE : "mengunggah"
    USER |o..o{ CALIBRATION_CERTIFICATE : "mengonfirmasi"
    ASSET |o..o{ CALIBRATION_CERTIFICATE : "memiliki"

    ASSET {
        uuid asset_id PK
        uuid location_id FK "Opsional untuk hasil impor"
        uuid import_id FK "Kosong untuk entri manual"
        string asset_name
        string brand
        string model
        string serial_number
        string inventory_number "Tidak unik"
        string condition "Wajib: B, RR, atau RB"
        string photo_reference "Opsional"
        int acquisition_year
        text notes
        timestamp archived_at
        timestamp created_at
        timestamp updated_at
    }
    LOCATION {
        uuid location_id PK
        string name
    }
    INVENTORY_IMPORT {
        uuid import_id PK
        uuid imported_by FK
        string file_name
        string file_digest "Tidak unik"
        timestamp imported_at
        int saved_count
        int rejected_count
    }
    USER {
        uuid user_id PK
        string identity UK "Identitas akun"
    }
    CALIBRATION_CERTIFICATE {
        uuid certificate_id PK
        uuid asset_id FK "Kosong hingga konfirmasi"
        string certificate_number
        date calibration_date
        date next_calibration_date
        string issuer
        string stated_result
        string file_reference
        string matching_status
        uuid uploaded_by FK
        timestamp uploaded_at
        uuid confirmed_by FK
        timestamp confirmed_at
    }
```

Sistem membuat tautan QR dari `asset_id` yang tetap. Label cetak bukan entitas terpisah. Tautan QR tidak menggantikan login.

Dokumen berstatus `pending` atau `needs_review` belum memiliki tautan aset. Untuk status `confirmed`, `asset_id`, `confirmed_by`, dan `confirmed_at` wajib terisi. Sertifikat lama tetap ada saat petugas menambahkan sertifikat baru.

### 9.4 Pemetaan Excel

| Kolom XLSX | Data tujuan | Aturan |
|---|---|---|
| `NO` | Tidak disimpan sebagai data aset | Nomor urut lembar, bukan identitas aset. |
| `NAMA BARANG` | `asset_name` | Wajib. |
| `MERK/MODEL` | `brand`, `model` | Tampilkan hasil pemisahan pada pratinjau. Jika tidak jelas, minta petugas meninjau. |
| `NOMOR SERI ALKES` | `serial_number` | Opsional; simpan sebagai teks. |
| `KONDISI` → `B`, `RR`, `RB` | `condition` | Wajib tepat satu tanda. |
| `NOMOR INVENTARIS` | `inventory_number` | Opsional; simpan sebagai teks. Laporkan nomor berulang setelah impor. |
| `FOTO ALKES` | `photo_reference` | Impor maksimal satu gambar tertanam per unit. Jika gagal, simpan tanpa foto dan tampilkan peringatan. |
| `TEMPAT` | `location_id` | Cocokkan otomatis dengan daftar lokasi. Jika kosong, tidak cocok, atau ambigu, simpan tanpa lokasi dan tampilkan peringatan. |
| `KET` | `notes` | Opsional. |

Satu baris adalah satu unit. Jika lembar sumber menggabungkan beberapa unit dalam satu baris, petugas perlu memisahkannya di Excel sebelum impor.

## 10. Product Architecture and Deployment

**Keputusan desain yang diusulkan:** standalone web application dengan desain API-first. Tidak menggunakan browser extension atau modul native SIMRS pada tahap MVP karena spesifikasi SIMRS existing belum diketahui.

```mermaid
flowchart LR
    A[Desktop Web] --> C[Responsive Web / PWA]
    B[Mobile Web] --> C
    C --> D[Backend API]
    D --> E[(Database inventaris)]
    D --> F[Private File Storage]
    D --> G[Document Extraction and Matching]
    D -. Integrasi mendatang .-> H[SIMRS existing]
```

- Gunakan satu aplikasi web responsif dan satu backend untuk mengurangi kompleksitas pengembangan dan pemeliharaan.
- Gunakan penyimpanan data inventaris dan penyimpanan dokumen yang persisten serta terlindungi.
- Sediakan API internal dengan kontrak yang terdokumentasi. Integrasi aktual dengan SIMRS/ASPAK bukan syarat penggunaan MVP dan memerlukan izin serta spesifikasi sistem tujuan.
- Pertimbangkan cloud atau on-premise sesuai kebijakan dan infrastruktur rumah sakit. Pemilihan teknologi, penyedia hosting, serta biaya akhir belum ditetapkan.
- Gunakan ekstraksi teks PDF sebelum OCR untuk mengurangi biaya pemrosesan. Penggunaan layanan AI eksternal memerlukan persetujuan rumah sakit dan evaluasi privasi serta biaya.

## 11. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Akses inventaris dan sertifikat harus memerlukan autentikasi dan otorisasi yang sesuai. |
| NFR-02 | Sistem harus mencegah akses langsung ke file sertifikat oleh pengguna yang tidak berhak. |
| NFR-03 | Sistem harus memvalidasi tipe, ukuran, dan isi file unggahan serta menangani file yang gagal diproses. |
| NFR-04 | Sistem harus menggunakan HTTPS untuk deployment operasional dan akses kamera browser yang aman. |
| NFR-05 | Sistem harus menyimpan data secara persisten dan mencatat perubahan penting, termasuk impor dan konfirmasi hubungan sertifikat. |
| NFR-06 | Sistem harus menyediakan prosedur backup dan pemulihan database serta file sebelum implementasi operasional. |
| NFR-07 | Antarmuka harus responsif pada komputer dan smartphone. Akses kamera yang ditolak tidak boleh memblokir pencarian manual. |
| NFR-08 | Kegagalan OCR atau layanan eksternal tidak boleh memblokir fungsi inventaris dan unggah sertifikat manual. |
| NFR-09 | QR code tidak boleh memuat data sensitif atau memberikan akses tanpa otorisasi. |
| NFR-10 | Prototipe harus menggunakan data sintetis atau data yang telah diizinkan; tidak memerlukan data pasien. |

Dukungan PWA tidak berarti sistem sudah bekerja offline sepenuhnya. Sinkronisasi offline tidak termasuk MVP.

## 12. Success Metrics and Validation Plan

Nilai awal belum diukur pada RS Menur. Target berikut merupakan usulan untuk uji prototipe, bukan hasil implementasi yang telah dicapai atau komitmen kepada rumah sakit.

| Metrik | Metode pengukuran | Target uji awal (usulan) |
|---|---|---|
| Waktu menemukan profil alat | Bandingkan pencarian Excel dan pemindaian QR untuk alat yang sama | Pengurangan median waktu ≥ 50% |
| Waktu menemukan sertifikat | Bandingkan pencarian existing dan akses dari profil alat | Pengurangan median waktu ≥ 50% |
| Waktu migrasi inventaris | Bandingkan input ulang manual dan proses impor, termasuk pemeriksaan data | Pengurangan median waktu ≥ 50% |
| Waktu pemrosesan sertifikat | Bandingkan upload manual per aset dan upload massal, termasuk konfirmasi dan koreksi | Pengurangan median waktu ≥ 50% |
| Akurasi saran pencocokan | Jumlah saran benar dibagi jumlah sertifikat yang mendapat saran, pada data berlabel | ≥ 95% pada sampel uji; laporkan juga cakupan saran dan ukuran sampel |
| Ketepatan penyimpanan final | Periksa relasi dokumen terhadap aset pada hasil uji | Tidak ada salah pemasangan dalam skenario acceptance test |
| Task completion | Petugas menyelesaikan tugas inti tanpa bantuan pengembang | ≥ 90% tugas uji selesai |
| Biaya adopsi tahun pertama | Hitung hosting, penyimpanan, label, migrasi, pelatihan, pemeliharaan, dan biaya integrasi jika ada | Target ditetapkan setelah validasi anggaran dan estimasi TCO |

Gunakan tugas dan data yang sebanding untuk mengukur proses sebelum dan sesudah. Laporkan ukuran sampel, kegagalan, waktu koreksi, dan batas generalisasi. Akurasi pencocokan tidak boleh ditafsirkan sebagai validitas klinis atau legal sertifikat.

**Model manfaat bisnis:**

```text
Waktu hemat (jam/tahun) = jumlah tugas per tahun × selisih waktu per tugas (menit) / 60
Nilai waktu hemat (Rp/tahun) = waktu hemat × estimasi biaya tenaga kerja per jam
TCO tahun pertama = biaya implementasi awal + biaya operasional tahun pertama
```

Hindari menyamakan nilai waktu kerja dengan penghematan kas aktual. Dugaan keterbatasan dana perlu dibuktikan melalui diskusi anggaran. Estimasi sebelumnya dalam diskusi bukan penawaran resmi vendor maupun anggaran RS Menur.

## 13. Implementation Roadmap

| Tahap | Deliverable | Kriteria selesai |
|---|---|---|
| 1 — Foundation | Database aset, autentikasi, penyimpanan privat, profil alat | Profil dapat dibuat, dicari, dan diperbarui |
| 2 — Smart Migration | Import XLSX, pemetaan kolom, validasi, pembuatan profil per unit, ekspor | File contoh dapat diimpor dan kesalahan dapat diperiksa |
| 3 — QR Identification | Generate, cetak dan scan QR | QR membuka profil yang benar pada smartphone |
| 4 — Calibration Documents | Upload, preview, download, dan riwayat | Dokumen tersimpan pada profil yang tepat |
| 5 — Differentiation | Bulk upload, ekstraksi teks/OCR dan kandidat pencocokan | Pengguna dapat mengonfirmasi atau memperbaiki hasil sebelum penyimpanan |
| 6 — MVP Validation | Uji alur utama, uji kegagalan, demo, dan pengukuran | Acceptance criteria P0 diuji; hasil dan keterbatasan dicatat |
| Setelah MVP | Nameplate recognition; evaluasi integrasi SIMRS | Kebutuhan tervalidasi dan akses teknis tersedia |

Jika waktu hackathon terbatas, prioritaskan fitur dasar ketiga modul dan satu alur diferensiasi yang dapat didemonstrasikan dengan benar. Jangan mengorbankan akurasi identitas aset atau kontrol akses demi otomasi.

## 14. MVP Demo Scenario

Gunakan data inventaris dan sertifikat sintetis atau yang telah diizinkan.

1. Petugas mengunggah Excel dengan beberapa unit alat, satu nomor seri kosong, dan satu kandidat duplikat.
2. Sistem menyarankan mapping kolom dan menandai masalah data. Petugas memeriksa dan mengonfirmasi hasil impor.
3. Sistem membuat profil dan label QR untuk alat yang valid.
4. Petugas memindai satu QR menggunakan smartphone. Sistem membuka profil alat yang tepat.
5. Petugas memperbarui lokasi atau kondisi alat.
6. Petugas mengunggah beberapa sertifikat PDF. Sistem mengekstrak informasi dan menyarankan kandidat aset.
7. Petugas mengonfirmasi kecocokan yang benar dan menunda dokumen ambigu.
8. Petugas membuka sertifikat dari profil alat yang sama.

**Hasil demo:** satu profil alat menjadi pusat data inventaris, identifikasi QR, dan dokumentasi kalibrasi. Tunjukkan alur manual jika ekstraksi gagal.

## 15. Risks, Dependencies and Open Questions

| Risiko / ketidakpastian | Mitigasi atau validasi |
|---|---|
| Kondisi RS Menur mungkin berubah sejak 2025. | Konfirmasi kondisi saat ini kepada IPSRS. |
| Alasan keterbatasan dana belum terverifikasi. | Tanyakan rencana digitalisasi sebelumnya, anggaran, biaya vendor, dan hambatan pengadaan. |
| Contoh struktur tersedia, tetapi belum ada file XLSX berisi data uji. | Uji pemetaan dan gambar tertanam dengan file sintetis atau file yang diizinkan. |
| Nomor seri kosong, berulang, atau salah ketik. | Gunakan ID internal, flag kandidat duplikat, dan konfirmasi petugas. |
| QR ditempel pada alat yang salah atau rusak. | Verifikasi identitas sebelum pemasangan; sediakan pencetakan ulang dan pencarian manual. |
| OCR salah membaca nomor seri atau sertifikat memiliki format berbeda. | Gunakan konfirmasi wajib, review dokumen asli, dan fallback manual. |
| Otomasi tidak diperlukan atau justru menambah biaya. | Ukur jumlah dokumen, waktu proses manual, dan hasil pilot; tunda fungsi yang tidak memberi manfaat. |
| API SIMRS tidak tersedia atau membutuhkan biaya. | Jalankan sistem mandiri; evaluasi integrasi hanya setelah memperoleh akses dan persetujuan. |
| Sistem baru menambah duplikasi pencatatan. | Identifikasi sumber data resmi per field dan alur pelaporan sebelum adopsi. |
| Data atau dokumen bocor. | Terapkan hak akses, penyimpanan privat, HTTPS, dan evaluasi kebijakan keamanan rumah sakit. |

Pertanyaan prioritas untuk validasi: berapa jumlah unit alat; apakah setiap unit punya nomor inventaris atau nomor seri; seperti apa Excel existing; di mana sertifikat disimpan; berapa banyak sertifikat diproses; apakah petugas mengetik ulang metadata; siapa yang memiliki hak akses; serta berapa biaya dan anggaran adopsi yang dapat diterima.

## 16. References and Source Notes

- User persona Rina dan empathy map SIMRS RS Menur yang diberikan dalam percakapan proyek. Keduanya merupakan dokumen sementara dengan kutipan ilustratif.
- Percakapan dengan Ariq pada 6 Desember 2026, pukul 13.17–13.36 WIB, sebagaimana diberikan oleh pengguna. Informasi tentang penggunaan Excel dan dugaan hambatan dana merujuk pada diskusi tersebut.
- Diskusi feature scoping, competitive analysis, product architecture, dan value proposition dalam percakapan proyek.
- Referensi pembanding yang dibahas sebelumnya: [SAMRS Cloud](https://samrs.cloud/), [ASETIVA](https://asetiva.com/), dan [SIMPLE RSUD Soewandhie — buku panduan](https://rs-soewandhi.surabaya.go.id/wp-content/uploads/2025/03/Fix-Manual-Book-Simple-1-1.pdf). Tautan merupakan referensi awal dari diskusi; tidak dilakukan verifikasi ulang dalam penyusunan PRD ini.

**Catatan keputusan:** pilihan PWA, prioritas P0/P1, struktur data, hak akses, kriteria penerimaan, target uji, dan roadmap merupakan usulan desain untuk MVP. PRD ini belum merupakan spesifikasi yang disetujui RS Menur. Revisi setelah validasi pengguna, contoh Excel asli, contoh sertifikat, dan informasi teknis SIMRS tersedia.
