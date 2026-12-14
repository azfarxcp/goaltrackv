# GoalTrack v1.6.1 — Panduan Pasang

Isi folder ini adalah **proyek lengkap**. Jadikan **isi folder** ini (bukan foldernya) sebagai akar repo GitHub/Netlify, sehingga `index.html` sejajar dengan `package.json`.

```
index.html  package.json  netlify.toml  vite.config.js  .env.example
public/   (sw.js, manifest.json, icons/)
src/      (App.jsx, main.jsx, cloud.js, notify.js, reminders.js)
netlify/  (functions/push-cron, push-tick, push-test + lib/server.mjs)
```

Commit & push → Netlify build otomatis. Tanpa pengaturan tambahan, semua fitur jalan **kecuali** login Google dan notifikasi di luar aplikasi (butuh langkah di bawah).

---

## A. Login Google (Firebase, gratis, sekali saja)
1. https://console.firebase.google.com → **Add project**.
2. **Build → Authentication → Get started → Sign-in method → Google → Enable**.
3. **Authentication → Settings → Authorized domains → Add domain** → isi domain Netlify-mu (mis. `namamu.netlify.app`).
4. **Build → Firestore Database → Create database** (production, lokasi `asia-southeast2`).
5. Tab **Rules** → tempel → **Publish** (aturan ini sudah mencakup notifikasi push):
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} { allow read, write: if request.auth != null && request.auth.uid == uid; }
    match /push/{uid}  { allow read, write: if request.auth != null && request.auth.uid == uid; }
  }
}
```
6. **Project settings (gear) → Your apps → Web (`</>`)** → daftarkan → salin `firebaseConfig`.
7. ✅ **Sudah terisi** di file `.env.production` (proyek `goaltrackv`), jadi tidak perlu mengisi `VITE_FIREBASE_*` di Netlify. (Variabel yang diisi di Netlify, jika ada, akan menimpa file ini.)
8. **Deploys → Trigger deploy → Clear cache and deploy site**.

## B. Notifikasi di luar aplikasi (Web Push)
Notifikasi muncul di layar HP walau aplikasi ditutup, saat bermain game, atau membuka aplikasi lain. Syarat: **bagian A sudah jalan**, karena server membaca datamu dari cloud untuk tahu pengingat apa yang harus dikirim.

**1. Buat kunci VAPID** (di komputer yang punya Node.js):
```
npm install
npm run vapid
```
Muncul `Public Key` dan `Private Key`. (Tidak punya Node.js? Minta bantuan untuk membuatkan.)

**2. Buat kunci server Firebase:** Firebase → **Project settings → Service accounts → Generate new private key** → unduh file JSON. Dari file itu ambil `project_id`, `client_email`, `private_key`. **Jangan pernah mengunggah file JSON ini ke GitHub.**

**3. Tambahkan variabel di Netlify** (Environment variables):

| Variabel | Nilai | Scope |
|---|---|---|
| `VITE_VAPID_PUBLIC_KEY` | Public Key VAPID | Builds |
| `VAPID_PUBLIC_KEY` | Public Key VAPID (sama) | Functions |
| `VAPID_PRIVATE_KEY` | Private Key VAPID | Functions |
| `VAPID_SUBJECT` | `mailto:emailmu@gmail.com` | Functions |
| `FIREBASE_PROJECT_ID` | `project_id` | Functions |
| `FIREBASE_CLIENT_EMAIL` | `client_email` | Functions |
| `FIREBASE_PRIVATE_KEY` | `private_key` (tempel apa adanya, dari `-----BEGIN` sampai `END-----`) | Functions |
| `CRON_SECRET` | kata sandi acak panjang (opsional, lihat langkah 5) | Functions |

Atur *scope* seperti tabel agar total variabel fungsi tetap di bawah batas 4 KB milik Netlify.

**4. Deploy ulang** (Clear cache and deploy site). Pengiriman otomatis berjalan tiap 5 menit lewat `push-cron` (hanya berjalan di deploy *production*).

**5. (Opsional) Presisi tiap 1 menit:** jika jadwal bawaan Netlify tidak berjalan di paketmu atau ingin lebih tepat, buat cron gratis di https://cron-job.org dengan URL `https://SITUSMU.netlify.app/.netlify/functions/push-tick?key=CRON_SECRET`, interval 1 menit.

**6. Aktifkan di HP:** buka situs → login Google → **Pengaturan → Notifikasi → Aktifkan notifikasi di luar aplikasi** → izinkan. Ketuk **Kirim tes push**, lalu tutup aplikasi: notifikasi harus tetap muncul.

### Catatan per perangkat
- **Android (Chrome):** langsung bisa. Jangan "force stop" Chrome, dan matikan penghemat baterai ketat untuk Chrome/GoalTrack (beberapa merek HP menahan notifikasi).
- **iPhone/iPad:** wajib iOS 16.4+, buka situs di Safari → **Bagikan → Tambah ke Layar Utama**, lalu buka dari ikon itu dan aktifkan notifikasi.
- Ketepatan ±5 menit (jadwal Netlify) atau ±1 menit (jika memakai cron-job.org).
- Pengingat mengikuti zona waktu perangkat yang terakhir didaftarkan.

### Jika tidak masuk
| Gejala | Penyebab / solusi |
|---|---|
| Kartu bilang "belum dipasang" | `VITE_VAPID_PUBLIC_KEY` belum terisi atau belum deploy ulang |
| Tes push error "Konfigurasi server belum lengkap" | Ada variabel server di tabel yang belum diisi (nama disebut di pesan) |
| Tes berhasil tapi pengingat tidak datang | Pastikan "Aktifkan Pengingat" menyala, jenis pengingat aktif, dan data sudah tersinkron (status "Tersinkron" di kartu akun) |
| Login Google gagal | Domain belum masuk *Authorized domains* |

## C. Cadangan manual
**Pengaturan → Ekspor Cadangan (.json)** tetap bisa dipakai tanpa akun/internet.

## D. Logo/ikon tidak berubah setelah deploy?
Ikon sangat sering "menempel" di cache. Ikon di versi ini memakai nama file baru (`gt-*.png`) agar cache lama tidak terpakai, tetapi pastikan juga:

1. **Hapus folder `public/icons` lama di repo** sebelum menyalin folder baru, supaya tidak ada file ikon lama yang tersisa. Pastikan `public/favicon.ico` ikut ada.
2. Di Netlify buka **Deploys** dan pastikan deploy terbaru berstatus *Published*. Lalu **Trigger deploy → Clear cache and deploy site**.
3. Buka `https://SITUSMU.netlify.app/icons/gt-icon-512.png` — harus tampil logo **G** hitam-perak. Jika yang tampil gambar lain, file di repo belum terganti.
4. **Tab browser (favicon):** muat ulang keras (Ctrl+Shift+R; di HP: hapus data situs lewat pengaturan browser). Favicon kadang baru berganti setelah menutup semua tab situs.
5. **Aplikasi yang sudah di-install ke layar utama:** ikonnya terkunci saat dipasang. Hapus ikon lama, buka situs lagi, lalu **Tambah ke Layar Utama** ulang (iPhone) / **Install** ulang (Android).
