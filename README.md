# Notification API

Aplikasi backend untuk mengelola data pengguna, perangkat, dan pengiriman notifikasi menggunakan Firebase Cloud Messaging (FCM).

Project ini menyediakan API untuk mengelola perangkat pengguna, menyimpan riwayat notifikasi, serta melakukan pengujian request dan response menggunakan Postman.

## 🚀 Features

- **User Management** — Mengelola data pengguna.
- **Device Management** — Mengelola perangkat yang telah terdaftar.
- **FCM Integration** — Integrasi Firebase Cloud Messaging untuk mengirimkan push notification.
- **FCM Token Management** — Menggunakan token perangkat sebagai tujuan pengiriman notifikasi.
- **Notification Management** — Mengelola data dan riwayat notifikasi.
- **Postman Collection** — Memudahkan pengujian API menggunakan HTTP request.

## 🛠️ Tech Stack

- Python
- MySQL
- Firebase Cloud Messaging (FCM)
- Firebase Admin SDK
- Postman
- HTML, CSS

## 📁 Project Structure

```text
notification_api/
│
├── postman/
│   └── postman.postman_collection.json
│
├── routes/
│
├── screenshots/
│   ├── datauser.png
│   ├── device.png
│   ├── notif.png
│   ├── request_response.png
│   └── riwayat.png
│
├── static/
├── templates/
│
├── .env.example
├── .gitignore
├── app.py
├── schema.sql
└── requirements.txt
```

**Catatan:** Struktur di atas merupakan gambaran direktori utama project. File seperti `schema.sql` dan `requirements.txt` dicantumkan apabila tersedia.

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/nathanedyansyah2-svg/pertemuan-10.git
```

Masuk ke direktori project:

```bash
cd notification_api
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Aktifkan virtual environment pada Windows:

```powershell
venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Environment Configuration

Buat file `.env` berdasarkan `.env.example`.

```powershell
Copy-Item .env.example .env
```

Sesuaikan konfigurasi database dan Firebase dengan environment yang digunakan.

### 5. Database Configuration

Project menggunakan MySQL dengan nama database:

```sql
kampus_notif
```

Buat database:

```sql
CREATE DATABASE kampus_notif;
```

Import file `schema.sql` untuk membuat struktur tabel database.

Tabel utama:

- `users`
- `devices`
- `notifications`
- `notification_recipients`

Pastikan konfigurasi koneksi database pada file `.env` sudah sesuai.

### 6. Firebase Configuration

Untuk mengaktifkan Firebase Cloud Messaging:

1. Buka Firebase Console.
2. Pilih project Firebase yang digunakan.
3. Masuk ke **Project Settings**.
4. Buka tab **Service Accounts**.
5. Generate private key menggunakan Firebase Admin SDK.
6. Simpan file credential sebagai `service-account.json` pada lokasi yang sesuai dengan konfigurasi aplikasi.

**Important:** Jangan mengunggah file `service-account.json` ke repository publik karena berisi credential sensitif.

### 7. Run Application

Pastikan virtual environment sudah aktif, kemudian jalankan:

```bash
python app.py
```

Aplikasi akan berjalan sesuai konfigurasi host dan port yang telah ditentukan pada project.

## 🔗 API Endpoints

Berikut beberapa contoh endpoint API yang digunakan untuk mengelola data pengguna, perangkat, dan notifikasi.

**Base URL**

```text
http://localhost:5000/api
```

### 1. User Management

- `GET /users` — Menampilkan seluruh data pengguna.
- `GET /users/{id}` — Menampilkan detail pengguna berdasarkan ID.
- `POST /users` — Menambahkan data pengguna.
- `PUT /users/{id}` — Memperbarui data pengguna.
- `DELETE /users/{id}` — Menghapus data pengguna.

### 2. Device Management

- `GET /devices` — Menampilkan seluruh perangkat.
- `GET /devices/{id}` — Menampilkan detail perangkat.
- `POST /devices` — Mendaftarkan perangkat baru.
- `PUT /devices/{id}` — Memperbarui data perangkat.
- `DELETE /devices/{id}` — Menghapus data perangkat.

### 3. Notification Management

- `GET /notifications` — Menampilkan seluruh notifikasi.
- `GET /notifications/{id}` — Menampilkan detail notifikasi.
- `POST /notifications` — Membuat dan mengirim notifikasi.
- `GET /notifications/history` — Menampilkan riwayat notifikasi.

**Note:** Endpoint di atas merupakan contoh dokumentasi. Sesuaikan URL, HTTP method, dan parameter dengan route yang benar-benar tersedia pada project.

## 📱 Firebase Cloud Messaging (FCM)

Firebase Cloud Messaging digunakan sebagai layanan pengiriman push notification ke perangkat yang sudah terdaftar pada sistem.

### FCM Token

FCM Token merupakan token unik yang diberikan Firebase kepada setiap instance aplikasi pada perangkat. Token ini digunakan sebagai identitas tujuan pengiriman notifikasi.

Alur penggunaan:

1. Perangkat mendapatkan FCM Token melalui Firebase Messaging.
2. Token dikirimkan ke backend melalui API.
3. Backend menyimpan informasi perangkat beserta token.
4. Backend menggunakan token tersebut untuk mengirimkan notifikasi melalui Firebase Admin SDK.
5. Perangkat menerima push notification apabila proses pengiriman berhasil dan konfigurasi perangkat sudah sesuai.

**Note:** FCM Token dapat berubah sewaktu-waktu. Oleh karena itu, aplikasi perlu menangani pembaruan token agar informasi perangkat tetap valid.

## 📮 Postman API Testing

Project ini menyediakan Postman Collection untuk mempermudah proses pengujian endpoint API.

### Import Collection

1. Buka aplikasi Postman.
2. Klik tombol **Import**.
3. Pilih file berikut:

```text
postman/postman.postman_collection.json
```

4. Tunggu hingga collection berhasil diimpor.
5. Jalankan request sesuai kebutuhan.

### API Testing

Postman digunakan untuk melakukan pengujian beberapa HTTP method:

- HTTP GET
- HTTP POST
- HTTP PUT
- HTTP DELETE

Pengujian mencakup pengelolaan data pengguna, perangkat, dan notifikasi sesuai endpoint yang tersedia pada aplikasi.

## 📸 Application Screenshots

### 1. Manajemen pengguna

<img width="1907" height="945" alt="image" src="https://github.com/user-attachments/assets/2aaad6a7-a1a5-48f7-bab6-df8d968330a8" />


Tampilan pengelolaan data pengguna.

### 2. Manajemen perangkat

<img width="1907" height="945" alt="image" src="https://github.com/user-attachments/assets/a8d0c123-73e0-4777-9245-0df376b8dce4" />


Tampilan data perangkat yang telah terdaftar.

### 3. Manajemen notifikasi

<img width="1907" height="945" alt="image" src="https://github.com/user-attachments/assets/90c79210-300b-4a10-b72e-dc09e450fa95" />


Tampilan pengelolaan notifikasi.

### 4. Permintaan & Respons API

<img width="1907" height="945" alt="image" src="https://github.com/user-attachments/assets/209c2587-a290-4773-8f9d-48126038ded5" />


Pengujian request dan response API menggunakan Postman.

### 5. Histori notifikasi

<img width="1907" height="945" alt="image" src="https://github.com/user-attachments/assets/e2a70f15-f21d-4a1e-b068-498206c9488d" />


Tampilan riwayat pengiriman notifikasi.

### 6. Hasil notifikasi yang di terima di device

<img width="575" height="1280" alt="WhatsApp Image 2026-12-07 at 09 18 25" src="https://github.com/user-attachments/assets/86bbe18d-8185-444f-abce-492252efdd52" />


## 🔐 Security

Beberapa file dan direktori yang tidak boleh diunggah ke repository publik:

- `.env`
- `service-account.json`
- `venv/`
- `__pycache__/`

Gunakan `.env.example` sebagai template konfigurasi tanpa menyertakan credential asli.

## 👨‍💻 Development

Project **Notification API** dikembangkan sebagai implementasi backend API untuk pengelolaan pengguna, perangkat, dan notifikasi dengan integrasi Firebase Cloud Messaging serta database MySQL.
