# Dokumentasi API - Gateway Alfalah Bot

Selamat datang di Dokumentasi API Gateway Alfalah Bot. Dokumen ini memberikan informasi detail mengenai cara kerja API, format request dan response, autentikasi, serta pembagian modul API yang tersedia.

## Informasi Dasar
- **Base URL**: `https://api.alfalah.sch.id/api` (atau `http://localhost/api` untuk pengembangan lokal)
- **Content-Type**: `application/json`
- **Accept**: `application/json`

## Standar Format Response

Semua endpoint mengembalikan data dalam format JSON yang konsisten.

### 1. Response Sukses (200 OK, 201 Created)
```json
{
  "status": "success",
  "message": "Pesan informasi sukses.",
  "data": { ... }
}
```

### 2. Response Validasi Gagal (422 Unprocessable Entity)
```json
{
  "message": "The given data was invalid.",
  "errors": {
    "field_name": [
      "Pesan error validasi."
    ]
  }
}
```

### 3. Response Autentikasi Gagal (401 Unauthorized)
```json
{
  "message": "Email atau password yang Anda masukkan salah."
}
```

## Daftar Modul Dokumentasi
- [Autentikasi (Auth)](./auth.md)
- [Informasi Kuota (Kuota)](./kuota.md)
- [Pendaftaran Siswa Baru (Pendaftaran)](./pendaftaran.md)
- [Tagihan Siswa (Tagihan)](./tagihan.md)
