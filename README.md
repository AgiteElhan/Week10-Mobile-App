# Backend Sistem Notifikasi Kampus (Python Flask) Pertemuan 10

## Deskripsi

Project ini merupakan backend untuk sistem notifikasi kampus yang dibuat menggunakan **Python Flask** dan terintegrasi langsung dengan aplikasi mobile Flutter.
Backend ini berfungsi untuk mengirimkan notifikasi kepada pengguna melalui Firebase Cloud Messaging (FCM). Ketika admin mengirimkan notifikasi melalui backend Python, notifikasi tersebut akan diteruskan oleh Firebase dan muncul pada aplikasi Flutter yang sudah terhubung.
Project ini menggunakan MySQL sebagai database untuk menyimpan data pengguna, perangkat, riwayat notifikasi, dan status pembacaan notifikasi.

## Teknologi yang Digunakan

- **Python Flask** – Framework untuk membuat REST API dan web admin.
- **MySQL** – Database untuk menyimpan data pengguna dan notifikasi.
- **Firebase Authentication** – Mengelola proses login pengguna.
- **Firebase Cloud Messaging (FCM)** – Mengirimkan notifikasi ke perangkat Flutter.
- **Flutter & Dart** – Framework untuk aplikasi mobile.

## Cara Kerja Sistem

Alur pengiriman notifikasi pada project ini:

1. Admin membuka halaman backend Python.
2. Admin memilih pengguna atau target penerima notifikasi.
3. Admin mengisi judul dan isi pesan notifikasi.
4. Backend Flask memproses permintaan dan mengambil token FCM penerima dari database MySQL.
5. Backend mengirimkan pesan melalui Firebase Cloud Messaging.
6. Firebase meneruskan notifikasi ke perangkat pengguna.
7. Aplikasi Flutter menerima dan menampilkan notifikasi.

## Struktur Project

```text
notification_api/
│
├── app.py
├── auth.py
├── config.py
├── db.py
├── fcm.py
├── responses.py
│
├── routes/
│   ├── admin_api.py
│   ├── helpers.py
│   ├── mobile_api.py
│   └── web.py
│
├── templates/
├── static/
│
├── schema.sql
├── seed.sql
├── requirements.txt
├── .env.example
├── Dockerfile
└── docker-compose.yml
```

## Persiapan

Sebelum menjalankan backend, pastikan beberapa kebutuhan berikut sudah tersedia:

- Python sudah terinstal.
- MySQL sudah berjalan.
- Firebase project sudah dibuat.
- Firebase Authentication sudah dikonfigurasi pada aplikasi Flutter.
- Firebase Cloud Messaging sudah diaktifkan.

## Instalasi dan Konfigurasi

### 1. Masuk ke Folder Backend

```bash
cd notification_api
```

### 2. Buat Virtual Environment

```bash
python -m venv venv
```

Aktifkan virtual environment:

**Windows:**

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Konfigurasi Database MySQL

Buka HeidiSQL atau phpMyAdmin, kemudian import file:

```text
schema.sql
```

Database yang digunakan:

```text
kampus_notif
```

Jika ingin menggunakan data contoh, import juga file `seed.sql`.

### 5. Konfigurasi Environment

Salin file `.env.example` menjadi `.env`.

```bash
copy .env.example .env
```

Sesuaikan konfigurasi database, API Key admin, dan konfigurasi Firebase sesuai kebutuhan project.

Pastikan kredensial Firebase Admin SDK sudah disiapkan agar backend dapat mengirimkan notifikasi melalui FCM.

**Catatan:** File `.env` dan kredensial Firebase tidak boleh diunggah ke repository GitHub.

## Menjalankan Backend

Setelah semua konfigurasi selesai, jalankan perintah:

```bash
python app.py
```

Jika berhasil, backend dapat diakses melalui:

```text
http://localhost:5000
```


## Integrasi dengan Flutter

Aplikasi Flutter menggunakan Firebase Authentication untuk login dan Firebase Cloud Messaging untuk menerima notifikasi.

Setiap perangkat memiliki FCM Token yang digunakan sebagai alamat tujuan pengiriman notifikasi.

Token tersebut disimpan pada database MySQL dan dihubungkan dengan akun pengguna melalui tabel `devices` dan `users`.

Dengan integrasi ini, backend dapat mengirimkan notifikasi kepada pengguna tertentu maupun beberapa pengguna sekaligus.

## Pengujian Notifikasi

Pengujian dilakukan dengan langkah berikut:

1. Jalankan backend Python.
2. Jalankan aplikasi Flutter pada emulator atau perangkat Android.
3. Login menggunakan akun yang sudah terdaftar.
4. Pastikan perangkat sudah mendapatkan dan mendaftarkan FCM Token ke backend.
5. Buka halaman web admin backend.
6. Pilih penerima notifikasi.
7. Masukkan judul dan isi notifikasi.
8. Klik tombol kirim.
9. Periksa perangkat Android untuk memastikan notifikasi berhasil diterima.

## Hasil Pengujian

<em>Contoh dokumentasi hasil pengujian dapat ditambahkan di bagian ini.</em>

### Notifikasi pada Aplikasi Flutter

![Notifikasi berhasil diterima pada aplikasi Flutter](assets/notif.png)

### Halaman Pengiriman Notifikasi Backend

![Halaman pengiriman notifikasi backend Python](assets/admin_notif.png)

### Halaman Detail Notifikasi

![Halaman pengiriman notifikasi backend Python](assets/detail_notif.png)

