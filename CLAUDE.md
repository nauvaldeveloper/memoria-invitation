# Memoria Invitation

Web undangan **Memoria — Perayaan Perjalanan Hima SIKC** (Himpunan Mahasiswa Sistem Informasi Kota Cerdas, Telkom University).
Jumat, 18 Desember 2026, 17.25–20.40 WIB (open gate 17.25, acara mulai 18.25), Aula FIT Telkom University. Dress code: Formal (tanpa contoh kostum).
User (Nauval, `nauval16`) ngobrol pakai Bahasa Indonesia santai; balas dengan gaya yang sama.

## Aturan kerja (wajib)
- **Jangan commit/push.** User yang commit dan push sendiri. Biarkan perubahan uncommitted.
- **PIN panitia tidak boleh ditulis di kode/dokumen.** PIN hanya ada di Script Properties Apps Script (`PANITIA_PIN`).
- **Jangan menulis data ke Google Sheets asli** saat mengecek. Untuk cek backend live, pakai probe yang gagal aman (token palsu, NIM fiktif, PIN salah).
- Jangan mengarang tanggal/jam/lokasi acara. Semua info acara ada di `js/config.js` (`EVENT_INFO`).
- Kalau tanggal/venue berubah, **gambar pratinjau link WA juga harus dibuat ulang** (tulisannya menyatu di gambar, tidak ketemu lewat grep): `assets/og-image-v2.jpg`, 1200×630. Pakai nama file baru (v3, dst.) dan ganti di meta `index.html` + `tiket.html` supaya cache WA tidak menampilkan yang lama.
- Konten resmi (rundown, Do's & Don'ts dari divisi keamanan) ditulis persis seperti yang diberikan user.
- Palet warna tetap palet awal: emas `#d4af37`, velvet `#4a0404`, hitam `#0a0a0a` (palet lain pernah dicoba dan ditolak karena pucat).

## Stack
- Situs statis di Vercel: https://memoria.sikc.my.id (subdomain dari dosen, CNAME di Cloudflare DNS only; https://memoria-invitation.vercel.app tetap jalan) (repo `nauvaldeveloper/memoria-invitation`, branch `main`, deploy otomatis saat push).
- Tailwind via CDN dengan `tailwind.config` inline di tiap HTML; font Cinzel, Playfair Display, Inter.
- Library CDN: qrcodejs 1.0.0, jsPDF 2.5.1, html5-qrcode 2.3.8, xlsx 0.18.5 (dimuat saat export).
- Backend: Google Apps Script (`apps-script/Code.gs`) + Google Sheets. Frontend memanggil `API_URL` di `js/config.js`.
- `.vercelignore` mengecualikan `apps-script/` dan `CLAUDE.md` (jangan sampai ikut ter-serve publik).

## Halaman
| File | Isi |
|---|---|
| `index.html` + `js/main.js`, `js/rsvp.js`, `js/event-actions.js`, `js/confetti.js` | Undangan: hero, about, rundown final 6 fase (17.25–20.40), dress code (Formal), Do's & Don'ts, galeri (4 foto + lightbox), RSVP (khusus mahasiswa, tanpa ajak teman), countdown, Maps/Kalender/Bagikan |
| `tiket.html` + `js/tiket.js` | Tiket QR via `?t=<token>`, unduh PDF/PNG, ubah kehadiran |
| `cek-tiket.html` | Cari tiket pakai NIM + nama → redirect ke `tiket.html?t=` |
| `checkin.html` + `js/checkin.js` | Panitia (login PIN): Scan QR, Cari Nama, Daftar Manual (mahasiswa saja), Peserta (filter + export xlsx) |

Galeri: foto di `assets/gallery/<nama>-800.jpg` dan `-1600.jpg` (srcset). Lightbox membaca daftar foto dari DOM (`[data-gallery-index]`), jadi menambah foto cukup tambah `<figure>` di HTML. Keterangan foto sengaja dikosongkan; kalau `<span><p>` ditambahkan lagi, otomatis tampil di foto dan lightbox.

## Backend (Apps Script)
- `doGet?action=ticket&t=<token>` → data tiket publik.
- `doPost` (body JSON, `Content-Type: text/plain`):
  - Publik: `rsvp`, `lookup`, `guest_remove` (sisa lama), `attendance` — diautentikasi lewat token pendaftar.
  - Panitia (butuh `pin`): `login`, `list`, `checkin` (token / nim / guestId), `walkin`.
- NIM yang sudah terdaftar → `exists` + token, data tidak diubah. **Undangan khusus mahasiswa: fitur ajak teman/tamu sudah dihapus** (frontend dan backend; `guest_add`/`walkin_guest` tidak ada lagi, `teman` di rsvp diabaikan). Baris Tamu lama tetap bisa dibuka tiketnya dan di-check-in. Pendaftaran terbuka untuk semua jurusan (jurusan diketik bebas, disimpan huruf besar).
- Keamanan: `LockService`, `safeText_` (anti formula injection), frontend pakai `textContent` (anti XSS).
- Kolom Sheet (`Sheet1`): A Timestamp, B NIM, C Nama, D Angkatan, E Kehadiran, F Pesan, G Status Check-In, H Token, I Sumber, J Jurusan, K Kategori (Mahasiswa/Tamu), L Pengundang (NIM), M Asal, N Instansi, O ID Tamu (`T` + 10 karakter terakhir uuid).

### Deploy Apps Script
Perubahan `Code.gs` harus di-paste user ke editor Apps Script lalu:
**Deploy → Kelola deployment → ikon pensil pada deployment yang aktif → Versi: Versi baru → Deploy.**
Jangan bikin "Deployment baru" (URL-nya berubah). Deployment aktif hanya satu, ID diawali `AKfycbzs2UAu...` (sama dengan `API_URL` di `js/config.js`); deployment lama sudah diarsipkan. Perubahan yang cuma frontend tidak perlu deploy Apps Script.

## Cara tes (tidak ada test suite di repo)
Tes sebelumnya ditulis di scratchpad sesi dan bisa sudah hilang. Pola yang dipakai:
- **Backend:** muat `Code.gs` di `node:vm` dengan mock `SpreadsheetApp`/`LockService`/`PropertiesService`/`ContentService`/`Utilities` (termasuk `deleteRow`), lalu panggil `doPost`/`doGet`.
- **Frontend:** server HTTP statis kecil di Node + Chrome headless (`C:/Program Files/Google/Chrome/Application/chrome.exe --headless=new --remote-debugging-port=...`) dikendalikan lewat CDP WebSocket; `API_URL` di-intercept/mock. Hapus kelas `.reveal` (`opacity-0 translate-y-10`) sebelum mengukur layout. Tailwind CDN kadang flaky, ulangi kalau gagal sekali.
- **Cek live tanpa menulis data:** `curl` ke `API_URL` dengan token palsu / NIM fiktif / PIN salah, dan bandingkan file live Vercel dengan lokal.
- Cek layar: screenshot di 1280×900 (desktop) dan 390×844 (HP), tidak boleh ada scroll samping.

## Pekerjaan terbuka
- Hapus data uji coba di Sheets (NIM 9999…, "Uji Coba", dan teman-temannya) sebelum link disebar.
- Pertimbangkan ganti PIN panitia.
- Tailwind CDN berisiko saat hari-H (bisa ditawarkan build CSS lokal).
