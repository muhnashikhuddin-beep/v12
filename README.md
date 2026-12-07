# Kalender Falak v60

Proyek Android *Kalender Falak* siap build otomatis melalui **GitHub Actions** (tanpa perlu install Android Studio).

## Pembaruan Utama (v60)
- **Pilihan Sumber Deklinasi & Akses Thul asy-Syams Manual di Bar Kontrol:**
  - **Waktu Sholat:** Bar kontrol (HP & Desktop/Tablet) kini memiliki pilihan langsung **Deklinasi Ephemeris (Otomatis)**, **Thul asy-Syams Otomatis (23° 26' 40")**, dan **Thul asy-Syams Manual (Input L)** yang langsung sinkron dengan Pengaturan.
  - **Roshdul Qiblat:** Bar kontrol kini menyediakan pilihan **Deklinasi Ephemeris**, **Thul asy-Syams Otomatis (23° 26' 40")**, **Thul asy-Syams Manual (Input L)**, serta **Input Manual Deklinasi (D) & Selisih Waktu (S)**.
  - **Deklinasi Matahari:** Bar kontrol kini menyediakan pilihan **Deklinasi Ephemeris (Otomatis)**, **Thul asy-Syams Otomatis (23° 26' 40")**, dan **Thul asy-Syams Manual (Input L)**.
- **Pembulatan Ta'dilul Ayyam (No. 9) ke Kelipatan 5° Terdekat (Atas/Bawah):**
  - Diterapkan seragam pada **Ijtima' Taqribi**, **Gerhana Bulan Al Anwar Taqribi**, dan **Gerhana Matahari Al Anwar Taqribi**: nilai *Muqawwam asy-Syams* dibulatkan ke derajat terdekat lalu diambil kelipatan 5° terdekat (misalnya `257° 51'` → `258°` → lebih dekat ke `260°` sehingga `Ta'dilul Ayyam = 0° 11'`, persis seperti contoh kitab hal. 19).

## Cara Build APK di GitHub
1. Unggah seluruh isi folder proyek ini ke repositori GitHub Anda.
2. Buka tab **Actions** pada repositori GitHub Anda.
3. Pilih workflow **Build Kalender Falak APK** lalu tunggu selesai (hijau).
4. Unduh file **`Kalender-Falak-APK`** (`Kalender-Falak-v60.apk`) pada bagian **Artifacts**.
