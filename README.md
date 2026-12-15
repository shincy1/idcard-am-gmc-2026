# ID Card Diklat AM GMC 2026

Website statis (tanpa build) untuk membuat ID card peserta.

- `index.html` : halaman + logika (unggah foto, nama, unduh PNG/JPG/PDF)
- `template.webp` : desain ID card (area green screen sudah dilubangi)
- `fonts/special-elite.woff2` : font typewriter untuk nama

## Deploy ke Vercel
Import repo ini di Vercel. Framework Preset: **Other**, build command dan output directory dikosongkan.
Setiap `git push` ke branch utama otomatis menjadi deployment baru.

Catatan: halaman harus dibuka lewat `https://` atau `http://localhost` (bukan klik dua kali file), supaya fitur unduh bisa berjalan.
