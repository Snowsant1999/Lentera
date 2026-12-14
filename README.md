![Lentera Cover](docs/images/cover.jpg)

# Lentera

Aplikasi Android layanan kampus untuk pelaporan insiden mahasiswa (**Siaga**) dan pengelolaan magang (**Magang Hub**) berbasis **Supabase**.

## Preview Tampilan

| Dashboard Mahasiswa | Dashboard Siaga | Dashboard Magang |
| :---: | :---: | :---: |
| ![Dashboard Mahasiswa](docs/images/dashboard-mahasiswa.jpg) | ![Dashboard Siaga](docs/images/dashboard-siaga.jpg) | ![Dashboard Magang](docs/images/dashboard-magang.jpg) |

## Ringkasan

Lentera adalah aplikasi Android native berbahasa **Kotlin** dan **Jetpack Compose** untuk layanan kemahasiswaan kampus, menggabungkan modul **Lentera Siaga** (pelaporan insiden dan permintaan informasi) serta **Magang Hub** (direktori tempat magang dan pelacakan lamaran) di atas backend **Supabase**, lengkap dengan alur navigasi mahasiswa, pengelolaan profil, dan notifikasi status di latar belakang.

## Fitur Utama

- **Autentikasi & Sesi**: Login mahasiswa berbasis NIM melalui RPC Supabase (`get_email_by_nim`), pemulihan kata sandi *deep-link*, dan kontrol sesi aktif tunggal.
- **Lentera Siaga**: Modul pelaporan insiden mahasiswa, lampiran bukti, dan permintaan informasi kampus.
- **Magang Hub**: Modul untuk menelusuri lowongan tempat magang, mengirim lamaran, dan memantau status pengajuan.
- **Keamanan Data (RLS)**: Row Level Security (RLS) PostgreSQL yang mengisolasi data dan pengajuan milik masing-masing mahasiswa.
- **Penyimpanan Privat**: Bucket Supabase Storage privat yang diakses melalui *Signed URL* untuk CV, transkrip, surat, dan lampiran laporan.

## Masalah & Solusi

### Masalah
Pelaporan insiden kampus dan administrasi magang sering tersebar di formulir terpisah dan ditangani secara manual. Mahasiswa kesulitan memantau status laporan atau lamaran, sementara dokumen sensitif seperti laporan, CV, dan transkrip membutuhkan perlindungan privasi yang ketat.

### Solusi
Lentera menyatukan pelaporan insiden dan pendaftaran magang dalam satu alur aplikasi untuk mahasiswa agar dapat mengirim laporan, menelusuri lowongan magang, memantau status pengajuan secara langsung, dan menerima notifikasi saat pengajuan diproses. Batasan akses di level database memisahkan laporan, CV, transkrip, dan surat milik masing-masing mahasiswa.

## Tantangan Teknis

Melindungi lampiran mahasiswa yang sensitif dan menjaga sesi aktif tunggal menuntut kontrol di level database, bukan hanya validasi di klien. Kami menerapkan kebijakan Row Level Security (RLS) PostgreSQL, *trigger* notifikasi database, migrasi *single-active-session*, serta hanya menyematkan *public anon key* pada `BuildConfig` tanpa *key* `service_role` di dalam APK.

## Catatan Pengembangan & Tech Stack

- **Platform**: Android (`minSdk 26`, `targetSdk 37`)
- **UI & Bahasa**: Kotlin, Jetpack Compose, Material 3, Coil
- **Jaringan & Background**: Ktor, WorkManager (`LenteraNotifWorker`)
- **Backend & Database**: Supabase (Auth, PostgreSQL, RLS, Storage, RPC), migrasi SQL di `supabase/migrations/` mengelola versi skema PostgreSQL, kebijakan RLS, dan *trigger* notifikasi
- **Build Release**: Mengaktifkan minifikasi R8/ProGuard (`isMinifyEnabled = true`)
