# GoalTrack v1.6.1 — Aplikasi Android, iOS & Windows

Satu kode (React + Vite) dibungkus menjadi:
- **Android & iOS** → Capacitor 7
- **Windows** → Electron (installer `.exe` + versi portable)

## Plugin yang tersambung
| Fungsi | Plugin | Platform |
|---|---|---|
| Pengingat terjadwal (tetap bunyi saat app ditutup) | `@capacitor/local-notifications` | Android, iOS |
| Login Google (Google memblokir login di WebView) | `@capacitor-firebase/authentication` (+ Firebase JS 11) | Android, iOS |
| Splash, status bar, lifecycle | `@capacitor/splash-screen`, `status-bar`, `app` | Android, iOS |
| Notifikasi Windows + tray + autostart | Electron `Tray`, Web Notification | Windows |

Web Push (VAPID/Netlify) tetap jalan untuk versi web/PWA. Di aplikasi native pengingat dijadwalkan lokal di perangkat (3 hari ke depan, diperbarui setiap aplikasi dibuka), jadi tidak butuh server.

## Cara membuat file instalnya (paling mudah: GitHub Actions)
1. Upload isi folder ini ke repo GitHub.
2. Tab **Actions → Build GoalTrack → Run workflow**.
3. Unduh hasil di bagian *Artifacts*:
   - `GoalTrack-android-apk` → `app-debug.apk` (langsung bisa di-install; izinkan "install dari sumber tidak dikenal")
   - `GoalTrack-windows` → `GoalTrack-1.6.1-Setup.exe` dan `-Portable.exe`
   - `GoalTrack-ios-unsigned-ipa` → IPA **belum bertanda tangan** (lihat catatan iOS)

## Wajib untuk login Google di Android/iOS
1. Firebase Console (proyek `goaltrackv`) → **Add app → Android**, package `com.vrate.goaltrack`, isi **SHA-1** (debug: `cd android && ./gradlew signingReport`; untuk APK dari GitHub Actions, SHA-1 keystore debug runner berubah-ubah → sebaiknya buat keystore sendiri). Unduh `google-services.json`.
2. Tambah app **iOS**, bundle ID `com.vrate.goaltrack`, unduh `GoogleService-Info.plist`.
3. Di GitHub → Settings → Secrets: `GOOGLE_SERVICES_JSON` (isi file json) dan `GOOGLESERVICE_INFO_PLIST` (isi file plist). Workflow memasangnya otomatis.
4. Pastikan **Authentication → Google** aktif.
Tanpa langkah ini aplikasi tetap jalan penuh secara lokal, hanya sinkronisasi cloud/login yang tidak aktif.

## Build manual
```bash
npm install
npm run android:open     # buka Android Studio → Build > Build APK
npm run ios:open         # butuh Mac + Xcode + CocoaPods
npm run desktop          # jalankan versi Windows/desktop untuk uji
npm run desktop:win      # bangun installer (jalankan di Windows)
```

## Catatan iOS
Apple hanya mengizinkan instal di iPhone lewat tanda tangan: **Apple Developer Program** (US$99/tahun → TestFlight/App Store), atau sideload IPA dengan AltStore/Sideloadly memakai Apple ID gratis (berlaku 7 hari). Untuk rilis resmi: buka `ios/App/App.xcworkspace` di Xcode, pilih Team, lalu Archive.

## Catatan teknis
- Windows: menutup jendela = sembunyi ke tray supaya pengingat tetap muncul; menu tray ada "Jalankan saat Windows menyala". Data tersimpan lokal per-perangkat (sinkron lewat akun Google).
- Android 12+: pengingat tepat-waktu butuh izin *Alarms & reminders*; bila ditolak, waktu bisa meleset beberapa menit. Beberapa merek HP perlu mematikan penghemat baterai untuk GoalTrack.
- Ikon & splash dibuat dari `public/icons/gt-icon-512.png` (`assets/`, regenerasi: `npx capacitor-assets generate`).
