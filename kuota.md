# Dokumentasi API - Informasi Kuota (Kuota)

Modul Kuota digunakan untuk mengelola dan memantau kuota Penerimaan Siswa Baru (SPMB) serta mutasi siswa di Sekolah Alfalah, baik untuk jalur reguler, boarding, inden, maupun mutasi.

## Endpoint List

Semua endpoint ini memerlukan autentikasi Bearer Token.

| Method | Endpoint | Keterangan | Autentikasi |
| :--- | :--- | :--- | :--- |
| `GET` | `/kuota` | Mengambil seluruh data kuota SPMB secara gabungan. | Ya |
| `GET` | `/kuota/boarding` | Mengambil detail kuota boarding. | Ya |
| `GET` | `/kuota/siswa-baru` | Mengambil data kuota khusus pendaftaran Siswa Baru. | Ya |
| `GET` | `/kuota/inden` | Mengambil data kuota pendaftaran Inden Satu Tahun. | Ya |
| `GET` | `/kuota/mutasi` | Mengambil data kuota pendaftaran jalur Mutasi (Pindahan). | Ya |

---

## 1. Ambil Semua Kuota (`GET /kuota`)

Mengambil seluruh informasi kuota SPMB, termasuk kuota boarding, siswa baru, inden, dan mutasi.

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
  | `jenjang` | `string` | Tidak | Memfilter kuota berdasarkan jenjang sekolah (contoh: `TK`, `SD`, `SMP`, `SMA`). |

  *Contoh Request URL:*
  ```http
  GET /api/kuota?jenjang=TK
  ```

### Response
- **Response Sukses (200 OK)**:
  ```json
  {
    "status": "success",
    "message": "Data kuota SPMB berhasil diambil.",
    "data": [
      {
        "jenjang": "TK",
        "kuota_boarding": {
          "kuota_laki_laki": 10,
          "kuota_perempuan": 10
        },
        "siswa_baru": [
          {
            "jenis_kelamin": "Laki-laki",
            "kuota_gender": 10,
            "program": [
              {
                "nama_program": "Internal",
                "metode": "kuota",
                "sisa_kuota_program": 10,
                "boarding": true
              }
            ]
          },
          {
            "jenis_kelamin": "Perempuan",
            "kuota_gender": 10,
            "program": [
              {
                "nama_program": "Eksternal",
                "metode": "tanggal",
                "berlaku_sampai": "2028-09-10",
                "boarding": false
              }
            ]
          }
        ],
        "inden_satu_tahun": [
          {
            "jenis_kelamin": "Laki-laki",
            "kuota_gender": 10,
            "program": [
              {
                "nama_program": "Internal",
                "metode": "kuota",
                "sisa_kuota_program": 10,
                "boarding": true
              }
            ]
          },
          {
            "jenis_kelamin": "Perempuan",
            "kuota_gender": 10,
            "program": [
              {
                "nama_program": "Eksternal",
                "metode": "tanggal",
                "berlaku_sampai": "2028-09-10",
                "boarding": false
              }
            ]
          }
        ],
        "mutasi": {
          "program": [
            {
              "nama_program": "Tarif Normal",
              "kelas": [
                {
                  "nama_kelas": "TK 1",
                  "kuota_mutasi_laki_laki": 10,
                  "kuota_mutasi_perempuan": 10
                },
                {
                  "nama_kelas": "TK 2",
                  "kuota_mutasi_laki_laki": 10,
                  "kuota_mutasi_perempuan": 10
                }
              ]
            }
          ]
        }
      }
    ]
  }
  ```

---

## 2. Ambil Kuota Boarding (`GET /kuota/boarding`)

Endpoint yang lebih kecil untuk mengambil kuota asrama (boarding) berdasarkan jenjang.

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
  | `jenjang` | `string` | Tidak | Memfilter kuota berdasarkan jenjang sekolah (contoh: `TK`). |

  *Contoh Request URL:*
  ```http
  GET /api/kuota/boarding?jenjang=TK
  ```

### Response
- **Response Sukses (200 OK)**:
  ```json
  {
    "status": "success",
    "message": "Data kuota boarding berhasil diambil.",
    "data": [
      {
        "jenjang": "TK",
        "kuota_boarding": {
          "kuota_laki_laki": 10,
          "kuota_perempuan": 10
        }
      }
    ]
  }
  ```

---

## 3. Ambil Kuota Siswa Baru (`GET /kuota/siswa-baru`)

Endpoint spesifik untuk memantau sisa kuota pendaftaran siswa baru reguler berdasarkan program dan jenis kelamin.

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
  | `jenjang` | `string` | Tidak | Memfilter kuota berdasarkan jenjang sekolah (contoh: `TK`). |
  | `jenis_kelamin` | `string` | Tidak | Memfilter data jenis kelamin (`Laki-laki` atau `Perempuan`). |

  *Contoh Request URL:*
  ```http
  GET /api/kuota/siswa-baru?jenjang=TK&jenis_kelamin=Perempuan
  ```

### Response
- **Response Sukses (200 OK)**:
  ```json
  {
    "status": "success",
    "message": "Data kuota siswa baru berhasil diambil.",
    "data": [
      {
        "jenjang": "TK",
        "jenis_kelamin": "Perempuan",
        "kuota_gender": 10,
        "program": [
          {
            "nama_program": "Eksternal",
            "metode": "tanggal",
            "berlaku_sampai": "2028-09-10",
            "boarding": false
          }
        ]
      }
    ]
  }
  ```

---

## 4. Ambil Kuota Inden Satu Tahun (`GET /kuota/inden`)

Endpoint spesifik untuk mengambil kuota pendaftaran inden (pendaftaran masa depan) satu tahun mendatang.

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
  | `jenjang` | `string` | Tidak | Memfilter kuota inden berdasarkan jenjang sekolah (contoh: `TK`). |
  | `jenis_kelamin` | `string` | Tidak | Memfilter berdasarkan jenis kelamin (`Laki-laki` atau `Perempuan`). |

  *Contoh Request URL:*
  ```http
  GET /api/kuota/inden?jenjang=TK&jenis_kelamin=Laki-laki
  ```

### Response
- **Response Sukses (200 OK)**:
  ```json
  {
    "status": "success",
    "message": "Data kuota inden berhasil diambil.",
    "data": [
      {
        "jenjang": "TK",
        "jenis_kelamin": "Laki-laki",
        "kuota_gender": 10,
        "program": [
          {
            "nama_program": "Internal",
            "metode": "kuota",
            "sisa_kuota_program": 10,
            "boarding": true
          }
        ]
      }
    ]
  }
  ```

---

## 5. Ambil Kuota Mutasi Kelas (`GET /kuota/mutasi`)

Endpoint spesifik untuk mengecek ketersediaan kuota siswa pindahan/mutasi yang masuk ke kelas tertentu yang sudah berjalan.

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
  | `jenjang` | `string` | Tidak | Memfilter kuota mutasi berdasarkan jenjang (contoh: `TK`). |
  | `kelas` | `string` | Tidak | Memfilter berdasarkan nama kelas spesifik (contoh: `TK 1`). |

  *Contoh Request URL:*
  ```http
  GET /api/kuota/mutasi?jenjang=TK&kelas=TK+1
  ```

### Response
- **Response Sukses (200 OK)**:
  ```json
  {
    "status": "success",
    "message": "Data kuota mutasi berhasil diambil.",
    "data": [
      {
        "jenjang": "TK",
        "nama_program": "Tarif Normal",
        "kelas": [
          {
            "nama_kelas": "TK 1",
            "kuota_mutasi_laki_laki": 10,
            "kuota_mutasi_perempuan": 10
          }
        ]
      }
    ]
  }
  ```
