# Scan Dokumen (Android)

Cara paling mudah: build APK otomatis lewat GitHub (tanpa Android Studio).

1. Buat akun di github.com, lalu buat repository baru (boleh Private).
2. Upload SELURUH isi folder ini (termasuk folder .github, www, assets) ke repository.
   Di web GitHub: Add file > Upload files. Pastikan folder .github ikut terunggah.
3. Buka tab Actions > "Build APK" > tunggu hijau (sekitar 5-8 menit). Jika belum jalan: Run workflow.
4. Klik run yang selesai > bagian Artifacts > unduh "ScanDokumen-APK" (zip), ekstrak, dapat app-debug.apk.
5. Kirim app-debug.apk ke HP, buka, izinkan "Instal dari sumber ini" jika diminta, lalu Instal.

Alternatif tanpa APK (PWA): upload folder www ke hosting HTTPS (Netlify/GitHub Pages),
buka di Chrome Android > menu ⋮ > "Instal aplikasi" / "Tambahkan ke layar utama".
