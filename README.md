# KasirPro Cloud POS — Proyek Siap Build Android (.APK) & iOS (.IPA)

Paket proyek ini sudah dikonfigurasi menggunakan **Capacitor** (`com.kasirpro.pos`) beserta **GitHub Actions Workflow** otomatis.

## Cara Build Otomatis di Cloud (Tanpa Android Studio & Tanpa Mac)
1. Buat repository baru di **GitHub** (misalnya `kasirpro-pos-mobile`).
2. Ekstrak file ZIP ini dan upload seluruh isinya ke repository GitHub tersebut.
3. Buka tab **Actions** di repository GitHub Anda, lalu jalankan workflow **Build Android APK & iOS IPA**.
4. Setelah selesai (±3–5 menit), unduh hasilnya di bagian **Artifacts**:
   - `KasirPro-POS-Android-APK` -> berisi `app-debug.apk` (langsung instal di HP/Tablet Android).
   - `KasirPro-POS-iOS-IPA` -> berisi `KasirPro-POS-iOS-Unsigned.ipa`.

## Cara Build Manual di Komputer Lokal
```bash
npm install
npx cap add android
npx cap add ios
npx cap sync
npx cap open android   # Membuka Android Studio -> Build APK
npx cap open ios       # Membuka Xcode (khusus macOS) -> Product -> Archive
```

## Sinkronisasi Multi-Perangkat (Firebase)
- Saat pertama diinstal, aplikasi berjalan dalam mode **Lokal** (aman tanpa error).
- Jika nanti Anda sudah membuat proyek di **Firebase Console** (Firestore Database), cukup buka aplikasi -> klik **Pengaturan Cloud Firebase** -> tempelkan JSON `firebaseConfig` Anda.
