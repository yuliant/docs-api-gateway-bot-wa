# Dokumentasi API - Tagihan Siswa (Tagihan)

Modul Tagihan digunakan untuk memproses pencarian, verifikasi, dan penarikan data tunggakan/tagihan pembayaran siswa di Sekolah Alfalah (seperti IJS, IKP, IPP) lengkap dengan nomor Virtual Account (VA) pembayaran.

## Endpoint List

Endpoint ini memerlukan autentikasi Bearer Token.

| Method | Endpoint | Keterangan | Autentikasi |
| :--- | :--- | :--- | :--- |
| `GET` | `/tagihan` | Mengambil data tagihan/tunggakan pembayaran siswa berdasarkan nomor induk. | Ya |

---

## 1. Ambil Data Tagihan (`GET /tagihan`)

Endpoint ini digunakan untuk mencari data tunggakan pembayaran siswa yang aktif beserta informasi Virtual Account pembayaran menggunakan nomor induk siswa.

### Request
- **Headers**:
  ```http
  Content-Type: application/json
  Accept: application/json
  Authorization: Bearer <token>
  ```
- **Query Parameters**:
  | Parameter | Tipe | Wajib | Deskripsi |
  | :--- | :--- | :--- | :--- |
  | `no_induk` | `string` | Ya | Nomor Induk Siswa yang ingin dicari tagihannya (contoh: `2026100123`). |

  *Contoh Request URL:*
  ```http
  GET /api/tagihan?no_induk=2026100123
  ```

### Response
- **Response Sukses (200 OK)**:
  ```json
  {
    "status": "success",
    "message": "Data tunggakan siswa berhasil ditemukan.",
    "data": {
      "no_induk": "2026100123",
      "nama_lengkap": "Budi Santoso",
      "jenjang": "TK",
      "judul": "Tagihan",
      "ijs": "Rp 7.000.000",
      "ikp": "Rp 6.000.000",
      "ipp": "Rp 7.000.000",
      "total": "Rp 20.000.000",
      "no_va": "161080200129",
      "status": "Belum terbayar"
    }
  }
  ```

- **Response Gagal - Siswa Tidak Ditemukan (404 Not Found)**:
  ```json
  {
    "status": "error",
    "message": "Data tunggakan siswa tidak ditemukan atau tagihan telah lunas."
  }
  ```

- **Response Validasi Gagal (422 Unprocessable Entity)**:
  ```json
  {
    "message": "The given data was invalid.",
    "errors": {
      "no_induk": [
        "Nomor induk siswa wajib diisi."
      ]
    }
  }
  ```
