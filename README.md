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
- Puisi dan kutipan Aceh dipertahankan dari materi sumber; sambutan serta doa Sunda lemes ditambahkan. Mohon validasi ejaan, ragam bahasa, dan kecocokan tutur Aceh maupun Sunda dengan keluarga sebelum publikasi.

## Catatan teknis
- Musik memerlukan interaksi pengguna untuk mulai diputar karena kebijakan autoplay browser.
- Audio memakai `preload="none"` agar tidak mengunduh musik sebelum dibutuhkan.
- Background memakai gradien champagne transparan, ilustrasi dahan sakura inline di sudut, dan kelopak canvas berlapis yang dijeda ketika tab tidak aktif.
- Pembukaan memakai palet blush pink, porselen, dan champagne yang selaras dengan isi undangan; ornamen merpati SVG berlapis detail bulu bergerak lembut tanpa aset eksternal.
- Permukaan panel editorial memakai warna porselen transparan ringan dengan kontras teks terjaga; reveal bertahap dan animasi menghormati preferensi `prefers-reduced-motion`.
- Kanvas sakura memakai jumlah partikel adaptif (8–22), dijeda saat tab tersembunyi, dan dimatikan saat reduced motion aktif.
- Sambutan pembuka memadukan Aceh dan Sunda; hitung mundur menuju waktu acara beralih ke status acara telah berlangsung setelah waktunya lewat.
- Tombol acara menyediakan salin alamat, Google Maps, dan unduhan kalender `.ics`; formulir RSVP menampilkan pratinjau serta pilihan sapaan sebelum membuka WhatsApp.
- Navigasi mengambang transparan menyediakan akses cepat ke bagian undangan, menyesuaikan posisi untuk penggunaan satu tangan di ponsel, dan menandai bagian yang sedang dibaca.
- Ritme section dan kartu memakai ukuran responsif; galeri mempertahankan rasio foto 3:4 pada ponsel dan desktop.
- Galeri foto memakai bingkai rasio 3:4 dan lightbox dengan navigasi tombol, swipe, serta tombol Escape.
- Layar pembuka terkunci pada viewport agar halaman di belakangnya tidak bergeser; kartu menyesuaikan area aman ponsel dan dapat digulir sendiri pada layar pendek dengan tombol buka tetap mudah dijangkau.
- RSVP membuka WhatsApp dengan teks terisi; pengunjung tetap menekan tombol kirim di WhatsApp.
- Nama tamu diambil dari parameter URL `?to=` dan ditampilkan sebagai teks, bukan HTML.
- Tidak ada backend, database, analytics, atau penyimpanan RSVP. Pesan diteruskan langsung ke WhatsApp.
