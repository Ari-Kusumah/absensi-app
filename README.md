# AbsensiKu — Sistem Absensi Karyawan Digital

Aplikasi absensi karyawan berbasis web, gratis, dapat diakses dari smartphone manapun.

---

## Teknologi yang Digunakan
- **Frontend**: HTML + CSS + JavaScript (tanpa framework, ringan & cepat)
- **Database**: Firebase Realtime Database (gratis hingga 1 GB data)
- **Hosting**: Vercel (gratis, URL custom tersedia)
- **PWA**: Bisa dipasang di Home Screen seperti aplikasi native

---

## Panduan Deploy Lengkap

### Langkah 1 — Buat Akun & Proyek Firebase

1. Buka [console.firebase.google.com](https://console.firebase.google.com)
2. Login dengan akun Google
3. Klik **Add project** → beri nama (contoh: `absensi-perusahaan`)
4. Nonaktifkan Google Analytics → klik **Create project**
5. Tunggu hingga selesai → klik **Continue**

### Langkah 2 — Aktifkan Realtime Database

1. Di sidebar kiri Firebase, klik **Build → Realtime Database**
2. Klik **Create database**
3. Pilih lokasi: **asia-southeast1 (Singapore)** — paling cepat untuk Indonesia
4. Pilih mode: **Start in test mode** (untuk pengembangan)
5. Klik **Enable**

> ⚠️ Untuk produksi, ganti rules database menjadi:
> ```json
> {
>   "rules": {
>     ".read": true,
>     ".write": true
>   }
> }
> ```
> Atau tambahkan autentikasi untuk keamanan lebih lanjut.

### Langkah 3 — Dapatkan Konfigurasi Firebase

1. Di Firebase, klik ikon **⚙️ (Project Settings)**
2. Scroll ke bawah → **Your apps** → klik ikon `</>`  (Web)
3. Beri nama app → klik **Register app**
4. Salin objek `firebaseConfig`:
```javascript
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "nama-proyek.firebaseapp.com",
  databaseURL: "https://nama-proyek-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "nama-proyek",
  storageBucket: "nama-proyek.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123:web:abc123"
};
```

### Langkah 4 — Edit File index.html

Buka file `public/index.html`, cari bagian:
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  ...
```
Ganti semua nilai `YOUR_...` dengan nilai dari Firebase Anda.

### Langkah 5 — Edit Data Karyawan

Masih di `public/index.html`, cari bagian `EMPLOYEES`:
```javascript
const EMPLOYEES = [
  { id: "EMP001", name: "Ahmad Fauzi", dept: "Departemen IT", pin: "1234", avatar: "AF" },
  ...
];
```
Edit sesuai nama, departemen, dan PIN karyawan perusahaan Anda.

**Format avatar**: 2 huruf inisial nama (contoh: "Budi Santoso" → "BS")

### Langkah 6 — Upload ke GitHub

1. Buat akun di [github.com](https://github.com) (gratis)
2. Klik **New repository** → beri nama `absensi-app` → **Public** → **Create**
3. Upload semua file dengan cara:
   - Klik **uploading an existing file**
   - Drag & drop seluruh folder `absensi-app`
   - Klik **Commit changes**

### Langkah 7 — Deploy ke Vercel

1. Buka [vercel.com](https://vercel.com) → **Sign up with GitHub**
2. Klik **New Project**
3. Pilih repository `absensi-app` → klik **Import**
4. Pada **Root Directory**, ketik: `public`
5. Biarkan semua setting lain default → klik **Deploy**
6. Tunggu 1–2 menit → aplikasi live!

Anda akan mendapat URL seperti: `https://absensi-app.vercel.app`

---

## Cara Pasang di Home Screen HP

### Android (Chrome)
1. Buka URL aplikasi di Chrome
2. Tap menu **⋮** (titik tiga) → **Add to Home screen**
3. Beri nama → **Add**
4. Ikon aplikasi muncul di Home Screen!

### iPhone / iPad (Safari)
1. Buka URL aplikasi di Safari
2. Tap ikon **Share** (kotak dengan panah ke atas)
3. Scroll → tap **Add to Home Screen**
4. Beri nama → **Add**

---

## Penggunaan Sehari-hari

1. Karyawan buka aplikasi dari Home Screen
2. Pilih nama sendiri → masukkan PIN
3. Tap **Absen Masuk** saat tiba di kantor
4. Tap **Absen Pulang** saat hendak pulang
5. Tab **Tim** untuk melihat status semua karyawan (cocok untuk HRD/admin)
6. Ekspor laporan CSV langsung dari tab Tim

---

## Fitur

- ✅ Absen masuk & pulang dengan timestamp
- ✅ Deteksi otomatis keterlambatan (default: terlambat jika masuk setelah 09:00)
- ✅ Riwayat log harian per karyawan
- ✅ Statistik kehadiran bulanan
- ✅ Panel tim untuk melihat status semua karyawan
- ✅ Ekspor laporan CSV
- ✅ Data real-time (semua perangkat update otomatis)
- ✅ Bisa dipasang di Home Screen seperti app native
- ✅ Gratis 100% (Firebase free tier + Vercel free tier)

---

## Kustomisasi

| Apa yang ingin diubah | Di mana |
|---|---|
| Nama & departemen karyawan | `EMPLOYEES` di `index.html` |
| PIN karyawan | Field `pin` di `EMPLOYEES` |
| Jam batas terlambat | `JAM_MASUK_BATAS` di `index.html` |
| Nama aplikasi | `<title>` dan teks "AbsensiKu" di `index.html` |
| Warna tema | Variabel `--blue` di bagian `:root` CSS |

---

## Kapasitas Gratis Firebase

| Batasan | Nilai |
|---|---|
| Data tersimpan | 1 GB |
| Transfer data | 10 GB/bulan |
| Koneksi bersamaan | 100 |
| Biaya | **Rp 0** |

Lebih dari cukup untuk 100+ karyawan selama bertahun-tahun.
