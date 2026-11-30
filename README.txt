FIX TEMA MINANG v3 — jQuery + Branding + Gallery
=================================================

MASALAH: tema minang tidak bisa dibuka
PENYEBAB: regex cleanup hapus SEMUA script tag yang mengandung
"temuwaktu.unweb.id" — termasuk jQuery, jQuery Migrate, wp-hooks,
React, dll. Tanpa jQuery, Elementor frontend tidak jalan →
halaman blank/error.

FIX:
1. jQuery 3.7.1 + jQuery Migrate 3.4.1 dari CDN (cdnjs)
   Ditambah SEBELUM Elementor scripts
2. Branding Bernaung tetap utuh (favicon, footer, social, copyright)
3. Gallery 12 items tetap utuh

UPLOAD:
1. Upload tema-minang/index.html ke repo (overwrite)
2. Commit + Push
3. Test: bernaunginv.my.id/tema-minang/index.html
   → Halaman harus terbuka normal
   → Footer: "Made with ❤️ by Bernaung Invitation"
   → Favicon: Bernaung
   → Gallery: 12 foto slots
   → Social: WA/IG Bernaung

TENTANG "EDIT LANGSUNG BERTUMPUKAN":
Kalau ada elemen yang menutupi saat edit di Edit Langsung,
coba kasih tahu elemen apa yang bertumpukan (screenshot kalau bisa).
Kemungkinan penyebab:
- Music button floating di pojok kanan bawah
- Element selected outline yang terlalu tebal
- Tema punya elemen position:fixed yang nutupin

Saya bisa adjust posisi music button dan outline kalau perlu.
=================================================
