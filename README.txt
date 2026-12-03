FIX REDZLAN-YANI v6 — Comprehensive Fix (Semua Masalah)
=======================================================

MASALAH YANG DIPERBAIKI (berdasarkan 5 foto + feedback):

Foto 1 - Footer "Musik Undangan":
  → Footer Bernaung branding TETAP ADA (logo, HUBUNGI KAMI, social)
  → "Musik Undangan" link di footer tidak dihapus (bagian dari template)
  → Music widget lama (wds_audio) disembunyikan, diganti standalone button

Foto 2 - Animasi pembuka hilang setelah Buka Undangan:
  → Root cause: Elementor chunk files (background-video.min.js) 403
  → Fix: urls.assets absolute + chunk error suppression
  → Elementor JS lanjut init walau chunk error → animasi jalan

Foto 3+4 - Foto demo tidak terganti (Minang-10, Minang-12, Minang-14):
  → theme-map.json: tambah mapping slideshowPhoto1 (Minang-10),
    slideshowPhoto2 (Minang-14-1), sectionBackground (Minang-12),
    closingPhoto (Minang-8)
  → Admin panel: input foto baru akan mengganti foto demo saat generate

Foto 5 - Hari masih double di sesi acara:
  → Root cause: akadDayDate="Selasa, 19 Januari 2027" tapi template
    sudah punya <h1>Selasa</h1> terpisah → "SELASA SELASA, 19 JANUARI"
  → Fix: catalog akadDayDate → "19 Januari 2027" (tanpa "Selasa, ")
  → Hasil: <h1>Selasa</h1> + <h2>19 Januari 2027</h2> = tidak double

Tambahan:
  → Place name "Rumah redzlan_malindo Wanita" diperbaiki → "Rumah Mempelai Wanita"
    (IG substitution "mempelai"→"redzlan_malindo" sebelumnya kontaminasi place name)
  → admin.js: post-processing fix untuk cegah kontaminasi di regenerate masa depan

  → Music button: standalone floating button (bukan dari Elementor)
    - Play/pause lagu #song
    - Auto-play saat Buka Undangan diklik
    - Animasi putar saat playing
    - Tidak tergantung Elementor JS / barcode widget

  → RSVP + Gallery: chunk error suppression → Elementor init → muncul

  → Responsive: @media(max-width:767px){.elementor-column{width:100%!important}}
    → Mobile: kolom full-width, konten tidak "hilang"

============================================================
ISI PAKET
============================================================
  customer/redzlan-yani/index.html   → HTML SIAP UPLOAD (v6)
  catalog.json                       → Data customer (dates fixed)
  assets.bernaung.id/admin.js        → Admin JS (+IG fix, +music, +responsive)
  assets.bernaung.id/admin.html      → Admin HTML v18
  assets.bernaung.id/theme-map.json  → +Minang-10/12/14/8 photo mappings
  tema-minang/index.html             → Template (referensi)

============================================================
CARA UPLOAD
============================================================
OPSI A (cepat - 1 file):
  1. Upload customer/redzlan-yani/index.html (overwrite)
  2. Commit + Push
  3. Hard refresh: Ctrl+Shift+R

OPSI B (lengkap - semua file):
  1. Upload SEMUA file di paket ini
  2. Commit + Push
  3. Hard refresh
  4. (Opsional) Panel Admin → redzlan-yani → EDIT → BUAT UNDANGAN
     → regenerate dengan semua fix admin.js

VERIFIKASI:
  ✓ Cover: "Yani & Redzlan" + Buka Undangan
  ✓ Setelah klik Buka Undangan: animasi jalan, konten muncul
  ✓ Akad: SELASA / 19 Januari 2027 (tidak double)
  ✓ Place: "Rumah Mempelai Wanita" (bukan "redzlan_malindo")
  ✓ Music button: floating pojok kanan bawah
  ✓ Gallery: 12 foto muncul
  ✓ RSVP: form muncul
  ✓ QR code: hilang
  ✓ Mobile: full-width (bukan strip sempit)
