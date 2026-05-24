# Dokumentasi API - Autentikasi (Auth)

Modul ini menangani autentikasi pengguna pada Gateway Alfalah Bot menggunakan Bearer Token (Laravel Sanctum).

> [!IMPORTANT]
> **Kebijakan Masa Berlaku Token (Expiration Policy)**
> Token yang dihasilkan melalui proses login memiliki masa aktif (expired) selama **1 Tahun (365 hari)** untuk kenyamanan operasional bot dan integrasi sistem eksternal jangka panjang.

## Endpoint List

| Method | Endpoint | Keterangan | Autentikasi |
| :--- | :--- | :--- | :--- |
| `POST` | `/login` | Mengautentikasi pengguna dan mengembalikan token. | Tidak |
| `POST` | `/logout` | Menghapus token yang sedang aktif digunakan. | Ya (Bearer Token) |
| `GET` | `/profil` | Mengambil data profil pengguna yang sedang login. | Ya (Bearer Token) |

---

## 1. Login Pengguna (`POST /login`)

Endpoint ini digunakan untuk mengautentikasi pengguna menggunakan email dan password. Jika berhasil, sistem akan mengembalikan Bearer Token yang valid selama **1 tahun**, beserta data profil singkat pengguna dan role-nya.

### Request
- **Headers**:
  ```http
  Content-Type: application/json
  Accept: application/json
  ```
- **Body (JSON)**:
  | Field | Tipe | Wajib | Deskripsi |
  | :--- | :--- | :--- | :--- |
  | `email` | `string` | Ya | Alamat email terdaftar pengguna. |
  | `password` | `string` | Ya | Password akun pengguna. |

  *Contoh Request Body:*
  ```json
  {
    "email": "admin@alfalah.sch.id",
    "password": "password123"
  }
  ```

### Response
- **Response Sukses (200 OK)**:
  ```json
  {
    "message": "Login berhasil.",
    "token": "1|abcdef1234567890...",
    "user": {
      "id": 1,
      "name": "Administrator",
      "email": "admin@alfalah.sch.id",
      "roles": [
        "admin-gateway"
      ]
    }
  }
  ```

- **Response Gagal (401 Unauthorized)**:
  ```json
  {
    "message": "Email atau password yang Anda masukkan salah."
  }
  ```

- **Response Validasi Gagal (422 Unprocessable Entity)**:
  ```json
  {
    "message": "The given data was invalid.",
    "errors": {
      "email": [
        "The email field is required."
      ],
      "password": [
        "The password field is required."
      ]
    }
  }
  ```

---

## 2. Logout Pengguna (`POST /logout`)

Endpoint ini digunakan untuk menghapus/mencabut *access token* yang saat ini sedang aktif digunakan oleh pengguna.

### Request
- **Headers**:
  ```http
  Content-Type: application/json
  Accept: application/json
  Authorization: Bearer <your_token_here>
  ```

### Response
- **Response Sukses (200 OK)**:
  ```json
  {
    "message": "Logout berhasil. Token telah dihapus."
  }
  ```

- **Response Gagal (401 Unauthorized)**:
  ```json
  {
    "message": "Unauthenticated."
  }
  ```

---

## 3. Profil Pengguna (`GET /profil`)

Endpoint ini digunakan untuk mengambil data lengkap profil pengguna yang sedang login berdasarkan token yang dikirimkan.

### Request
- **Headers**:
  ```http
  Content-Type: application/json
  Accept: application/json
  Authorization: Bearer <your_token_here>
  ```

### Response
- **Response Sukses (200 OK)**:
  ```json
  {
    "id": 1,
    "name": "Administrator",
    "email": "admin@alfalah.sch.id",
    "roles": [
      "admin-gateway"
    ]
  }
  ```

- **Response Gagal (401 Unauthorized)**:
  ```json
  {
    "message": "Unauthenticated."
  }
  ```
