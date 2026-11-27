RIDER RACE - PROYEK ANDROID

Isi proyek ini membungkus MotoGP.html sebagai aplikasi Android WebView.
Orientasi dikunci landscape, JavaScript dan penyimpanan lokal WebView aktif,
dan aplikasi memakai mode layar penuh.

CARA MEMBUAT APK
1. Ekstrak ZIP ini.
2. Buka folder RiderRaceAndroid menggunakan Android Studio.
3. Tunggu Gradle Sync selesai.
4. Pastikan Android SDK Platform 35 terpasang (SDK Manager).
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug akan tersedia di app/build/outputs/apk/debug/app-debug.apk.

CATATAN PENTING
- File HTML asli sudah disertakan di app/src/main/assets/index.html.
- HTML memuat Three.js dari CDN cdnjs.cloudflare.com jika berkas lokal
  three.min.js tidak tersedia. Karena itu, koneksi internet diperlukan untuk
  bagian tersebut. APK dapat dipasang, tetapi game mungkin tidak tampil
  sempurna tanpa koneksi saat pertama kali memuat library itu.
- Untuk distribusi publik, buat signed APK melalui Build > Generate Signed Bundle / APK.
