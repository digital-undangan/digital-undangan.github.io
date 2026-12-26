# Undangan Pernikahan Rizu & Mega

Paket statis siap dipasang di GitHub Pages, Vercel Static, Netlify, atau hosting HTML biasa.

## Struktur
- `index.html` — halaman undangan bertema luxury editorial, styling responsif, interaksi, galeri lightbox, dan RSVP WhatsApp.
- `assets/rizu.webp` — foto Rizu (hasil optimasi dari foto yang diberikan).
- `assets/mega.webp` — foto Mega (hasil optimasi dari foto yang diberikan).
- `assets/musik.mp3` — musik yang diberikan, diputar setelah pengunjung menekan tombol Buka Undangan.

## Cara memasang
1. Unggah `index.html`, folder `assets/`, dan `README.md` ke root repository/branch yang dipakai untuk deploy.
2. Pastikan nama folder dan file di dalam `assets/` sama persis (huruf kecil).
3. Deploy seperti biasa. Tidak perlu Tailwind, Three.js, Font Awesome, atau build step.
4. Uji di ponsel dan desktop, lalu uji tautan undangan personal, misalnya `?to=Keluarga%20Budi`.

## Konfigurasi yang perlu diperiksa sebelum publikasi
- Tanggal acara: Jumat, 1 Januari 2027 pukul 08.00 WIB. Teks tanggal pada halaman dan nilai `eventTime` sudah diselaraskan. Kalender Hijriah untuk tanggal tersebut tercantum sebagai 23 Rajab 1448 H pada kalender Indonesia; tanggal Hijriah dapat berbeda satu hari mengikuti penetapan/rukyat setempat.
- Nomor WhatsApp RSVP diperbarui sesuai konfirmasi: `+62 895-3283-23138` (format tautan WhatsApp: `62895328323138`). Pastikan nomor tersebut aktif dan terdaftar di WhatsApp.
- Lokasi dipertahankan: Gampong Alue Papeun, Kec. Nisam Antara, Kabupaten Aceh Utara, Aceh. Periksa pin Google Maps sebelum publikasi.
- Nama orang tua dipertahankan sesuai data sumber: Burhanudin dan Sugandi (Alm). Verifikasi ejaan dan format keluarga.
- Teks Aceh dipertahankan dari materi sumber; mohon validasi ejaan/bahasa dengan keluarga sebelum publikasi.

## Catatan teknis
- Musik memerlukan interaksi pengguna untuk mulai diputar karena kebijakan autoplay browser.
- Audio memakai `preload="none"` agar tidak mengunduh musik sebelum dibutuhkan.
- Background memakai gradien champagne transparan, ilustrasi dahan sakura inline di sudut, dan kelopak canvas berlapis yang dijeda ketika tab tidak aktif.
- Panel undangan memakai glassmorphism dengan kontras teks terjaga; reveal teks bertahap dan ornamen mengikuti preferensi `prefers-reduced-motion`.
- Navigasi mengambang transparan menyediakan akses cepat ke bagian undangan, menyesuaikan posisi untuk penggunaan satu tangan di ponsel, dan menandai bagian yang sedang dibaca.
- Ritme section dan kartu memakai ukuran responsif; galeri mempertahankan rasio foto 3:4 pada ponsel dan desktop.
- Galeri foto memakai bingkai rasio 3:4 dan lightbox dengan navigasi tombol, swipe, serta tombol Escape.
- Tata letak menyesuaikan area aman ponsel dan layar pendek; isi surat dapat digulir bila tinggi layar tidak mencukupi.
- RSVP membuka WhatsApp dengan teks terisi; pengunjung tetap menekan tombol kirim di WhatsApp.
- Nama tamu diambil dari parameter URL `?to=` dan ditampilkan sebagai teks, bukan HTML.
- Tidak ada backend, database, analytics, atau penyimpanan RSVP. Pesan diteruskan langsung ke WhatsApp.
