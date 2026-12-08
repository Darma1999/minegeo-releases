# MineGeo — rilis installer

Repo ini hanya berisi **installer MineGeo untuk Windows** (`MineGeo-Setup-<versi>.exe`) dan manifest pembaruan
(`minegeo-update.json`: versi, ukuran, SHA-256, catatan rilis). Rilis diterbitkan otomatis oleh GitHub Actions
setiap kali versi baru MineGeo dibangun.

Pengguna MineGeo tidak perlu mengunduh dari sini: buka **File → Pengaturan → Software Update Center** di dalam
aplikasi, lalu klik **Unduh Sekarang** dan **Pasang & Mulai Ulang**. MineGeo mengunduh, memverifikasi (SHA-256),
dan memasang pembaruan sendiri di folder instalasi yang sama.

Untuk instalasi pertama: unduh `MineGeo-Setup-<versi>.exe` dari rilis terbaru di halaman **Releases**, lalu jalankan.
