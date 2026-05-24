# Dokumentasi API - Pendaftaran Siswa Baru (Pendaftaran)

Modul Pendaftaran digunakan untuk memproses pendaftaran/registrasi calon siswa baru secara online pada Sekolah Al Falah. Proses ini mencakup pembuatan akun wali murid baru, pengisian formulir data diri calon siswa, riwayat kesehatan, informasi orang tua/wali, serta pengunggahan dokumen pendukung seperti bukti transfer pembayaran formulir, pas foto, dan piagam prestasi.

> [!IMPORTANT]
> **Integrasi dengan Modul Kuota**
> Sebelum melakukan submit pendaftaran, aplikasi klien **sangat disarankan** untuk melakukan pengecekan ketersediaan kuota melalui endpoint [Informasi Kuota (Kuota)](./kuota.md) (`GET /kuota/siswa-baru` atau `GET /kuota`). Pendaftaran akan ditolak oleh server jika kuota pada program beasiswa atau kapasitas gender yang dipilih telah penuh.

## Endpoint List

Endpoint registrasi ini bersifat publik karena ditujukan untuk calon wali murid baru yang belum memiliki kredensial login.

| Method | Endpoint | Keterangan | Autentikasi |
| :--- | :--- | :--- | :--- |
| `POST` | `/pendaftaran` | Mengirim data formulir registrasi beserta unggahan dokumen pendukung. | Tidak (Publik) |

---

## 1. Kirim Pendaftaran Siswa Baru (`POST /pendaftaran`)

Endpoint ini menerima seluruh data input form pendaftaran dari website SPMB beserta berkas fisik dalam format **Multipart Form Data**.

### Request
- **Headers**:
  ```http
  Content-Type: multipart/form-data
  Accept: application/json
  ```

- **Body (Form-Data)**:

  | Field | Tipe | Wajib | Deskripsi |
  | :--- | :--- | :--- | :--- |
  | **Kredensial Akun Wali** | | | |
  | `username` | `string` | Ya | Alamat email aktif wali murid (digunakan untuk username login). |
  | `password1` | `string` | Ya | Password untuk akun wali murid (Minimal 6 karakter). |
  | `password2` | `string` | Ya | Konfirmasi password (harus sama dengan `password1`). |
  | **Data Diri Calon Murid** | | | |
  | `name` | `string` | Ya | Nama lengkap calon murid. |
  | `jenjang` | `string` | Ya | Jenjang yang dituju. Pilihan: `1` (TK AL FALAH SURABAYA), `7` (DAY CARE AL FALAH SURABAYA), `8` (KB AL FALAH SURABAYA). |
  | `tempat_lahir` | `string` | Ya | Tempat lahir calon murid sesuai akta/KK. |
  | `tgl_lahir` | `string` | Ya | Tanggal lahir calon murid dengan format `YYYY-MM-DD`. |
  | `usia_siswa` | `numeric` | Ya | Usia calon murid dalam satuan tahun (contoh: `4`, `5`). |
  | `status_sekolah` | `string` | Ya | Status pendaftaran sekolah. Pilihan: `siswa baru`, `mutasi`, `siswa inden`. |
  | `jenis_kelamin` | `string` | Ya | Jenis kelamin calon murid. Pilihan: `L` (Laki-laki), `P` (Perempuan). |
  | `no_kk` | `string` | Ya | Nomor Kartu Keluarga calon murid (16 digit angka). |
  | `nik` | `string` | Ya | Nomor Induk Kependudukan (NIK) calon murid (16 digit angka). |
  | `sekolah_asal` | `string` | Tidak | Nama sekolah asal calon murid jika ada. |
  | `alamat_sekolah_asal` | `string` | Tidak | Alamat lengkap dari sekolah asal calon murid. |
  | **Riwayat Kesehatan** | | | |
  | `riwayat_kesehatan` | `string` | Ya | Riwayat kesehatan calon murid. Pilihan: `Tidak ada`, `Asma`, `Jantung`, `Alergi`, `Polio`, `Berkebutuhan Khusus/Disabilitas`, `Lainnya`. |
  | `riwayat_kesehatan_lainnya` | `string` | Kondisional | Wajib diisi jika `riwayat_kesehatan` bernilai `Lainnya`. |
  | **Saudara Kandung di LPF** | | | |
  | `nama_sdr1` | `string` | Tidak | Nama saudara kandung ke-1 yang sekolah/alumni LPF Surabaya. |
  | `kelas1` | `string` | Tidak | Kelas/jenjang saudara kandung ke-1. |
  | `nama_sdr2` | `string` | Tidak | Nama saudara kandung ke-2. |
  | `kelas2` | `string` | Tidak | Kelas/jenjang saudara kandung ke-2. |
  | `nama_sdr3` | `string` | Tidak | Nama saudara kandung ke-3. |
  | `kelas3` | `string` | Tidak | Kelas/jenjang saudara kandung ke-3. |
  | **Data Orang Tua / Wali** | | | |
  | `nama_wali` | `string` | Ya | Nama lengkap orang tua / wali murid. |
  | `no_telp` | `string` | Ya | Nomor WhatsApp aktif orang tua. Format wajib diawali `62` (contoh: `628123456789`) dan minimal 10 digit. |
  | `pekerjaan_wali` | `string` | Ya | Pekerjaan utama orang tua / wali murid. |
  | `pendapatan_wali` | `numeric` | Ya | Pendapatan bulanan orang tua/wali. Tanpa tanda titik/koma. Syarat minimum **Rp 10.000.000**. |
  | `instagram_ayah` | `string` | Ya | Akun Instagram ayah (wajib diawali karakter `@`). |
  | `instagram_ibu` | `string` | Ya | Akun Instagram ibu (wajib diawali karakter `@`). |
  | `alamat_wali` | `string` | Ya | Alamat lengkap orang tua / wali murid sesuai KTP/KK. |
  | `alamat_domisili` | `string` | Ya | Alamat domisili/tempat tinggal orang tua saat ini. |
  | **Program & Berkas (Upload)** | | | |
  | `program_beasiswa` | `string` | Ya | ID Program beasiswa/biaya. Pilihan: `33` (Umum / Tarif Normal), `34` (Prestasi Diskon IJS 20%), `35` (Eksternal Diskon IJS 15%), `36` (Internal Diskon IJS 25%). |
  | `boarding` | `string` | Ya | Opsi boarding sekolah. Pilihan: `Tidak` (Non Boarding), `Boarding Ikhwan/Putra`, `Boarding Akhwat/Putri`. |
  | `image` | `file` | Ya | Bukti transfer pembayaran formulir pendaftaran senilai **Rp 500.000** ke rekening **BSI (6000700327)** a.n **Lembaga Pendidikan Al Falah Surabaya**. Format: `jpg, jpeg, png, pdf`. Maksimal `10 MB`. |
  | `pas_foto` | `file` | Tidak | Pas foto ukuran 3x4 calon murid. Format: `jpg, jpeg, png`. Maksimal `10 MB`. Background merah, baju putih, dasi merah (putra) atau jilbab putih (putri). |
  | `foto_piagam_lomba` | `file` | Tidak | Berkas piagam penghargaan/lomba. Format: `jpg, jpeg, png`. Maksimal `10 MB`. |
  | `kode_voucher_tambahan` | `string` | Tidak | Kode voucher promo tambahan jika memiliki. |
  | `sumber_informasi` | `string` | Ya | Sumber media pertama kali memperoleh info SPMB. Pilihan: `Tiktok`, `Website`, `Instagram`, `Facebook`, `Youtube`, `Brosur`, `Referral/Saudara/Teman/dll`, `Lewat lokasi sekolah`, `Guru/Pegawai LPF Surabaya`. |
  | `terms` | `boolean` / `integer` | Ya | Persetujuan syarat dan ketentuan (Term & Conditions). Harus bernilai `true` atau `1`. |

### Response

- **Response Sukses (201 Created)**:
  Setelah pendaftaran berhasil, server akan membuat akun wali murid secara otomatis, mencatat data calon murid, dan mengirimkan pesan konfirmasi/notifikasi WhatsApp ke nomor yang telah didaftarkan.
  ```json
  {
    "status": "success",
    "message": "Pendaftaran berhasil dikirim. Akun Anda telah dibuat. Silakan cek notifikasi WhatsApp untuk langkah berikutnya.",
    "data": {
      "no_pendaftaran": "REG-2026-0033-0004",
      "nama_murid": "Muhammad Zaki",
      "email_wali": "wali.zaki@gmail.com",
      "jenjang": "TK AL FALAH SURABAYA",
      "program": "Umum (Tarif Normal)",
      "boarding": "Tidak",
      "status_pendaftaran": "Menunggu Verifikasi Pembayaran"
    }
  }
  ```

- **Response Gagal - Kuota Habis (400 Bad Request)**:
  Terjadi ketika program beasiswa atau kelas yang dipilih sudah tidak memiliki sisa kuota yang tersedia (misalnya Program Prestasi Diskon IJS 20% yang kuotanya sisa 0).
  ```json
  {
    "status": "error",
    "message": "Kuota untuk program Beasiswa 'Prestasi Diskon IJS 20%' telah habis. Silakan pilih program beasiswa lain."
  }
  ```

- **Response Gagal - Email Sudah Terdaftar (422 Unprocessable Entity)**:
  Terjadi jika alamat email wali murid sudah pernah terdaftar di sistem SPMB.
  ```json
  {
    "message": "The given data was invalid.",
    "errors": {
      "username": [
        "Email sudah terdaftar, silakan login untuk menambahkan siswa baru."
      ]
    }
  }
  ```

- **Response Gagal - Validasi Input Tidak Sesuai (422 Unprocessable Entity)**:
  Terjadi jika terdapat parameter wajib yang kosong, format berkas salah, atau syarat khusus tidak terpenuhi (misal pendapatan di bawah Rp 10.000.000 atau konfirmasi password tidak cocok).
  ```json
  {
    "message": "The given data was invalid.",
    "errors": {
      "password2": [
        "Konfirmasi password tidak cocok dengan password awal."
      ],
      "pendapatan_wali": [
        "jumlah minimum pendapatan yang disyaratkan adalah Rp 10.000.000."
      ],
      "no_telp": [
        "Nomor telepon wajib diisi dengan kode negara 62 dan minimal 10 digit."
      ],
      "image": [
        "Bukti transfer pembayaran wajib diunggah."
      ]
    }
  }
  ```
