# Sistem Informasi Peminjaman Barang & Ruangan Kampus

Aplikasi web terintegrasi untuk mendigitalisasi proses peminjaman aset kampus (proyektor, sound system, aula) di lingkungan Universitas Sunan Gresik. Sistem terdiri dari dua antarmuka web terpisah yang terhubung secara *real-time* ke satu basis data PostgreSQL terpusat melalui REST API Supabase.

**Pengembang:** Ahmad Yardan Alim Al Haidi (NIM: 25120025)  
**Program Studi:** Sistem Informasi, Fakultas Teknologi dan Rekayasa, Universitas Sunan Gresik

## Deployment Publik
- **App Peminjaman Mahasiswa:** https://peminjaman-mahasiswa.vercel.app (`peminjaman-mahasiswa.html`)
- **App Admin TU / Penjaga Barang:** https://admin-peminjaman.vercel.app (`admin-peminjaman.html`)
- **Backend REST API (Supabase PostgREST):** `https://wbhlnvdigjrwipovinjk.supabase.co`

## Arsitektur & Alur Data
```text
[App Mahasiswa (Vercel)] --\
                            +--> HTTPS / REST API (JSON) + JWT --> [Supabase (Auth, PostgREST, Realtime, PostgreSQL)]
[App Admin     (Vercel)] --/
```
- **Sinkronisasi *Real-Time*:** Menggunakan **Supabase Realtime** sehingga perubahan status dan stok dari App Admin langsung tercermin di App Mahasiswa tanpa *refresh* manual.
- **Alur Status Transaksi:** `Menunggu` → `Disetujui` / `Ditolak` → `Dipinjam` → `Dikembalikan`.

## Skema Tabel Utama
| Tabel | Kolom Utama | Keterangan |
| :--- | :--- | :--- |
| `barang` | `id`, `stok` *(+ kolom nama/deskripsi sesuai Table Editor)* | Data master inventaris & sisa stok barang |
| `peminjaman` | `id`, `nama_peminjam`, `nim`, `barang_id`, `jumlah`, `status`, `created_at` | Transaksi pengajuan dan riwayat peminjaman |

*Catatan Pemetaan UML:* Pada laporan analisis (Domain Class Diagram), `barang` dimodelkan sebagai kelas `AsetKampus`, sedangkan pencatatan transaksi dan serah terima dimodelkan terpisah ke kelas `Peminjaman` dan `Pengembalian` untuk memperjelas struktur konseptual.

## Ringkasan Endpoint API Utama
Header wajib untuk seluruh request `/rest/v1/*`:
- `apikey: <SUPABASE_ANON_KEY>` *(jangan pernah menggunakan `service_role` key di frontend)*
- `Authorization: Bearer <ACCESS_TOKEN_JWT>`
- `Content-Type: application/json` *(untuk POST/PATCH)*
- `Prefer: return=representation` *(agar POST/PATCH mengembalikan data JSON, bukan body kosong)*

| Method | Endpoint | Peran | Status Code | Fungsi |
| :--- | :--- | :--- | :---: | :--- |
| `POST` | `/auth/v1/token?grant_type=password` | Semua | `200`, `400`, `401` | Login Supabase Auth & dapatkan JWT |
| `GET` | `/rest/v1/barang?select=*` | Mahasiswa, Admin | `200`, `401` | Ambil daftar barang & stok terkini |
| `PATCH` | `/rest/v1/barang?id=eq.{id}` | Admin | `200`, `204`, `400` | Perbarui stok barang |
| `GET` | `/rest/v1/peminjaman?select=*` | Mahasiswa, Admin | `200`, `401` | Lihat daftar/riwayat peminjaman |
| `POST` | `/rest/v1/peminjaman` | Mahasiswa | `201`, `400`, `403`, `409` | Ajukan peminjaman baru (`Menunggu`) |
| `PATCH` | `/rest/v1/peminjaman?id=eq.{id}` | Admin | `200`, `204`, `400` | Ubah status transaksi |
| `POST` | `/rest/v1/rpc/setujui_peminjaman` | Admin | `200`, `400`, `403` | Setujui & kurangi stok secara atomik |

## Dokumentasi Interaktif & Pengujian API
- **OpenAPI 3.0.3 (Swagger):** Buka file `docs/openapi_peminjaman_kampus.json` di https://editor.swagger.io untuk melihat skema request/response dan kode error interaktif.
- **Postman Collection:** Import `docs/postman_peminjaman_kampus.json` ke Postman, isi variabel `anon_key` dan akun uji di tab *Variables*, jalankan request `Login`, lalu klik **Run collection** untuk menjalankan uji otomatis (CRUD + negative test validasi & keamanan).

## Keamanan & Validasi Sisi Server
- **Autentikasi:** Token JWT melalui Supabase Auth (hashing password otomatis oleh server).
- **Otorisasi:** **Row Level Security (RLS)** aktif pada tabel `barang` dan `peminjaman` (role `admin` disimpan di `app_metadata`, bukan input klien).
- **Validasi Server:** Constraint PostgreSQL (`stok >= 0`, `jumlah > 0`, pembatasan 5 nilai `status`) serta trigger `validasi_stok_pengajuan()` dan fungsi transaksi atomik `setujui_peminjaman(p_id)`.

## Cara Menjalankan secara Lokal
1. Clone repository ini.
2. Pastikan proyek Supabase aktif dan konfigurasi URL + `anon` key di file HTML mengarah ke proyek Supabase kamu (tanpa `service_role` key).
3. Jalankan file SQL hardening `validasi_rls_supabase.sql` secara bertahap melalui Supabase SQL Editor jika belum diterapkan.
4. Buka `peminjaman-mahasiswa.html` dan `admin-peminjaman.html` menggunakan ekstensi *Live Server* atau browser.
