# GetContact Telegram Bot

Bot Telegram (Node.js + SQLite) untuk melihat profil dan tag nomor telepon lewat API GetContact memakai credential Anda sendiri. Berjalan dengan long polling: tanpa webhook, domain, atau server database.

## Fitur
- **Cari Tag**: daftar tag (maksimal 60 ditampilkan), jika API mengembalikannya.
- **Lihat Profil**: nama, nomor, negara, jumlah tag, email, badge, kategori spam, tipe akun, dan foto (URL HTTPS).
- **Kuota harian** berbasis langganan. Admin tanpa batas.
- **Admin Panel**: credential, langganan, daftar pengguna, statistik.

## Persyaratan
- Node.js **22.13 atau lebih baru**. `package.json` menulis `>=22.5.0`, tetapi sebelum 22.13 modul `node:sqlite` masih memerlukan flag `--experimental-sqlite`.
- Token bot dari @BotFather.
- Telegram numeric ID Anda (untuk admin).
- HMAC secret (hex), serta Final Key (64 karakter hex) dan Token GetContact milik Anda.

## Instalasi
Tidak ada tahap kompilasi.

```bash
npm install
cp config.example.json config.json   # PowerShell: Copy-Item config.example.json config.json
npm run check                        # cek sintaks
npm start
```

Hentikan dengan `Ctrl+C`.

## Konfigurasi (`config.json`)

| Kunci | Keterangan | Default di kode |
|---|---|---|
| `botToken` | Token BotFather (wajib) | tidak ada |
| `adminIds` | Array ID admin | `[]` |
| `timezone` | Zona waktu reset kuota harian | `Asia/Jakarta` |
| `getcontact.baseUrl` | Alamat API | `https://pbssrv-centralevents.com` |
| `getcontact.countryCode` | Kode negara | `id` |
| `getcontact.androidOs` | Header `x-os` | `android 9` |
| `getcontact.appVersion` | Header `x-app-version` | `8.4.0` |
| `getcontact.lang` | Header `x-lang` | `en_US` |
| `getcontact.clientDeviceId` | Dipakai jika credential tanpa Device ID | kosong |
| `getcontact.hmacSecretKey` | Secret penanda tangan request (wajib) | tidak ada |

Credential **hanya** dibaca dari database. `getcontact.credentials` dan `dailyQuota` di `config.json` lama tidak dipakai kode.

## Pemakaian pertama
1. Kirim `/start`, lalu buka **Admin Panel**.
2. **Tambah Credential**, kirim dalam satu pesan:
   ```
   Nama akun
   FINAL_KEY
   TOKEN
   DEVICE_ID (opsional)
   ```
   Hapus pesan itu dari chat setelah tersimpan.
3. Untuk pengguna lain, **Beri Langganan** dengan format `TELEGRAM_ID HARI KUOTA_HARIAN`, contoh `123456789 30 20` (hari 1–3650, kuota 1–100000).

## Perintah

| Perintah | Fungsi |
|---|---|
| `/start`, `/menu` | Menu utama |
| `/cancel` | Batalkan input |
| `/admin` | Admin Panel (admin) |
| `/delcred ID` | Nonaktifkan credential (admin) |

Nomor: 7–15 digit, boleh diawali `+`; spasi, strip, dan kurung diabaikan. Gunakan kode negara, contoh `+628123456789`. Bot hanya merespons pesan di chat pribadi.

## Struktur proyek
```
├── index.js             Bot, menu, kuota, admin, database
├── src/getcontact.js    Enkripsi, signature, request API
├── config.example.json  Contoh konfigurasi
├── data/bot.sqlite      Dibuat otomatis
└── package.json
```

## Cara kerja API

| Menu | Endpoint | `source` |
|---|---|---|
| Cari Tag (`type=search`) | `POST /v2.8/number-detail` | `profile` |
| Lihat Profil (`type=profile`) | `POST /v2.8/search` | `search` |

- Body JSON: `countryCode`, `phoneNumber` (tanpa `+`), `source`, `token`.
- Enkripsi: AES-256-ECB dengan Final Key, hasil base64, dikirim sebagai `{"data": "..."}`.
- `x-req-signature`: base64 HMAC-SHA256 atas `<timestamp>-<JSON asli>`, kunci dari `hmacSecretKey`.
- Respons dengan `data` berupa string didekripsi memakai Final Key yang sama.
- Timeout 25 detik. Credential dipilih acak, tanpa failover.

## Database

| Tabel | Isi |
|---|---|
| `users` | Pengguna bot |
| `subscriptions` | Masa aktif dan kuota harian |
| `usage_daily` | Pemakaian per hari |
| `credentials` | Final Key, Token, Device ID (**teks polos**) |
| `logs` | Riwayat aksi (nomor yang dicari tidak disimpan) |
| `states` | Status input pengguna |

Kuota hanya berkurang jika request berhasil.

## Keterbatasan yang diketahui
- Setiap HTTP/status 403 dianggap permintaan CAPTCHA, padahal penyebabnya bisa lain. Bot tidak melewati CAPTCHA.
- "Pencarian hari ini" di Admin Panel membandingkan tanggal UTC (`logs.created_at`) dengan tanggal lokal, sehingga keliru di sekitar pergantian hari.
- Masa langganan memakai waktu lokal mesin, sedangkan reset kuota memakai `timezone`.
- Kuota dipotong setelah respons, jadi beberapa request yang berjalan bersamaan bisa melewati batas.
- Daftar tag yang sangat panjang bisa melebihi batas pesan Telegram (4096 karakter).
- Pembuatan credential otomatis, pendaftaran akun, dan VerifyKit tidak tersedia.

## Troubleshooting

| Gejala | Solusi |
|---|---|
| `node:sqlite` tidak ditemukan | Upgrade Node.js ke 22.13+ |
| `Cannot find module` | Jalankan `npm install` |
| `401 Unauthorized` | Periksa `botToken` |
| `409 Conflict` | Bot yang sama berjalan di tempat lain |
| `Final Key harus berupa 64 karakter hex` | Perbaiki credential |
| `API menolak permintaan` | Periksa HMAC secret, Token, Device ID, `appVersion` |

## Keamanan dan privasi
- Jangan bagikan atau commit `config.json` dan `data/*.sqlite*`. Jika pernah ikut dalam ZIP, ganti token bot lewat BotFather.
- Hasil pencarian adalah data pribadi orang lain. Patuhi UU Pelindungan Data Pribadi dan ketentuan layanan GetContact. Akses API di luar aplikasi resmi dapat membuat akun diblokir.
