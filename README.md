# Tugas Pertemuan 9 - Integrasi REST API Flask & MySQL dengan Flutter

Project aplikasi mobile berbasis Flutter (`tugas_am_pertemuan9`) yang terintegrasi dengan backend **REST API Python Flask & MySQL** (`notification_api`), mencakup autentikasi Firebase Auth, manajemen profil mahasiswa, sinkronisasi FCM Device Token, Kotak Masuk notifikasi beserta lampiran gambar, serta pelacakan status baca (*read receipt*) secara *end-to-end*.

## Biodata Mahasiswa
- **Nama:** Farhan Al Maki
- **NIM:** 1124160203
- **Kelas:** TI 24 P SE 3
- **Program Studi:** Teknik Informatika - Software Engineering

## Alur Kerja & Implementasi
1. **Autentikasi & Sinkronisasi Profil (`POST /api/me/login` & `PUT /api/me`):** Setelah login melalui Firebase Authentication, aplikasi mengirimkan Firebase ID Token sebagai *Bearer Token* ke backend Flask untuk mencatat sesi login, menyinkronkan data profil ke tabel `users` di database MySQL (`kampus_notif`), serta memperbarui data NIM, Program Studi, Angkatan, dan Nomor HP.
2. **Registrasi Perangkat (`POST /api/me/devices`):** Aplikasi meminta izin notifikasi perangkat, mengambil **FCM Device Token**, dan mendaftarkannya ke tabel `devices` pada database MySQL agar backend dapat mengirimkan push notification ke perangkat tujuan.
3. **Kotak Masuk & Status Baca (`GET /api/me/notifications` & `PATCH .../read`):** Notifikasi yang dikirim dari Web Admin (`http://localhost:5000`) diterima secara *real-time* di perangkat Android (baik saat *foreground*, *background*, maupun *terminated*), tersimpan di halaman **Kotak Masuk** lengkap dengan tampilan gambar notifikasi, dan otomatis menandai status **dibaca** pada tabel `notification_recipients` ketika dibuka.

## Dokumentasi Tampilan
<table>
  <tr>
    <td align="center"><b>1. Dashboard & Profil User</b></td>
    <td align="center"><b>2. Kotak Masuk Notifikasi</b></td>
    <td align="center"><b>3. Detail & Gambar Notifikasi</b></td>
    <td align="center"><b>4. User & Device Terdaftar (Web Admin)</b></td>
    <td align="center"><b>5. Riwayat Status Dibaca (Web Admin)</b></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshot/ss1.png" width="220" alt="Dashboard dan Profil User"></td>
    <td align="center"><img src="assets/screenshot/ss2.png" width="220" alt="Kotak Masuk Notifikasi"></td>
    <td align="center"><img src="assets/screenshot/ss3.png" width="220" alt="Detail dan Gambar Notifikasi"></td>
    <td align="center"><img src="assets/screenshot/ss4.png" width="260" alt="User dan Device Terdaftar"></td>
    <td align="center"><img src="assets/screenshot/ss5.png" width="260" alt="Riwayat Status Dibaca"></td>
  </tr>
</table>