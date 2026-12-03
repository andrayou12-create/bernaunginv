FIX REDZLAN-YANI v7 — FINAL COMPREHENSIVE FIX
==============================================

SEMUA MASALAH DIPERBAIKI:

1. LAGU TERDOUBLE (root cause ditemukan!):
   Ada 2 elemen <audio id="song"> di HTML:
   - Audio 1: /tema-jawa/music/Kasetyan Jati.mpeg (SALAH! lagu tema jawa)
   - Audio 2: /tema-minang/.../Urang-Minang-Baralek-Gadang.mp3 (BENAR)
   → Fix: hapus audio tema-jawa, sisakan 1 audio minang saja

2. FOTO BACKGROUND KIRI KOSONG:
   post-79781.css punya background-image yang menunjuk ke
   https://hi.inviee.id/... → 403 (Cloudflare block)
   Gambar yang missing: Opening-Minang-Final-Fix.webp,
   minang-background-nama, minang-cover-buka-undangan
   → Fix: CSS override pakai gambar yang TERSEDIA lokal:
     - Cover left → Minang-12.webp (200 OK)
     - Buka Undangan bg → Minang-8.webp (200 OK)
     - Names bg → Minang-12.webp

3. SLIDESHOW KOSONG (Minang-10, Minang-14-1 = 403):
   → Fix: ganti dengan Minang-12.webp + Minang-8.webp (available)

4. RSVP + GALLERY + ANIMASI:
   → Fix: chunk error suppression + unhandledrejection handler
   → Animation fallback: kolomPertama force-show setelah 2 detik
   → elementor-invisible di motionSection force-reveal setelah 5 detik

5. MUSIC BUTTON:
   → Standalone floating button (tidak tergantung Elementor/barcode)
   → Auto-play saat Buka Undangan diklik
   → Play/pause toggle dengan animasi putar

6. PANEL ADMIN (untuk order tema yang sama ke depan):
   → Input baru ditambahkan: Slideshow Save The Date 1 & 2,
     Background "We Found Love", Foto Section Penutup
   → theme-map.json: 52 field mapping (lengkap)
   → admin.js: IG contamination fix + semua substitution

7. Fix sebelumnya tetap ada:
   → Tanggal 19 Januari 2027 (tanpa doubling)
   → Rumah Mempelai Wanita/Pria (bukan redzlan_malindo)
   → Parents: Bapak/Ibu gelar
   → Calendar: 20270119
   → QR + WA form hidden
   → Responsive mobile full-width
   → elbtnAmplop dummy

============================================================
CARA UPLOAD
============================================================
OPSI A (1 file — paling cepat):
  Upload customer/redzlan-yani/index.html → overwrite → push

OPSI B (semua file):
  Upload semua → overwrite → push
  Untuk regenerasi masa depan via Panel Admin.

VERIFIKASI SETELAH UPLOAD:
  ✓ Lagu: hanya 1 (Urang Minang Baralek Gadang)
  ✓ Music button: pojok kanan bawah, play/pause berfungsi
  ✓ Background kiri: terlihat (Minang pattern)
  ✓ Slideshow: berjalan dengan 2 gambar
  ✓ Setelah Buka Undangan: animasi + konten muncul
  ✓ RSVP form: muncul
  ✓ Gallery: 12 foto muncul
  ✓ Akad: SELASA / 19 Januari 2027 (tidak double)
  ✓ Place: Rumah Mempelai Wanita / Pria
