FIX LENGKAP TEMA MINANG — 5 Issues
====================================

ISSUE 1: Nama pengantin double
  Status: NORMAL (bukan bug)
  Penjelasan: Tema Minang punya nama di MULTIPLE section:
    - Hero: "Yani & Redzlan"
    - Animation: "Yani" / "&" / "Redzlan" (terpisah untuk animasi)
    - Bride section: "Yani" / "Yani Safitri, S.T."
    - Groom section: "Redzlan" / "Redzlan Malindo, S.T."
    - Closing: "Yani & Redzlan"
  Ini design tema, bukan double. Semua sudah terganti dengan benar.

ISSUE 2: Foto tidak terganti + edit panel bertumpuk
  Penyebab: Customer page generated dari tema broken (no jQuery)
  Fix: Regenerate customer (lihat LANGKAH di bawah)

ISSUE 3: Hari acara bertumpuk (KAMIS SELASA)
  Penyebab: "Selasa, 19 Januari 2027" → akadDayDate diganti full
    "Selasa" + "Selasa, 19 Januari 2027" = BERTUMPUK
  Fix: admin.js sekarang strip day name dari akadDayDate
    "Selasa, 19 Januari 2027" → akadDayName="Selasa" + akadDayDate="19 Januari 2027"
  Setelah regenerate, tampil: "Selasa" / "19 Januari 2027" (tidak bertumpuk)

ISSUE 4: Gallery + RSVP tidak muncul
  Penyebab: jQuery tidak loaded → Elementor gallery + RSVP form tidak init
  Fix: tema-minang sekarang punya jQuery CDN ✓
  Setelah regenerate: gallery 12 foto + RSVP form akan muncul

ISSUE 5: Footer tidak sereragam
  Penyebab: tema-minang pakai footer Temu Waktu (berbeda layout)
  Fix: footer diganti dengan bernaung standard footer (dari tema-jawa)
    - Logo: /assets.bernaung.id/loading-bernaung.jpeg
    - Text: "Bernaung Invitation"
    - Social: WA, IG, TikTok, Link (bernaung)

UPLOAD:
1. tema-minang/index.html → overwrite
2. assets.bernaung.id/admin.js → overwrite
3. Edit admin.html: ganti admin.js?v=17 → admin.js?v=18
4. Commit + Push
5. Panel admin → Ctrl+Shift+R

LANGKAH SETELAH UPLOAD:
1. Tab Daftar Customer → EDIT redzlan-yani
2. Isi tanggal: "Selasa, 19 Januari 2027" (DENGAN tahun!)
3. Klik BUAT UNDANGAN (regenerate)
4. Hasil:
   - jQuery loaded → gallery muncul ✓
   - jQuery loaded → RSVP form muncul ✓
   - Tanggal: "Selasa" / "19 Januari 2027" (tidak bertumpuk) ✓
   - Footer: Bernaung Invitation (seragam) ✓
   - Foto: bisa di-edit via Edit Langsung ✓
====================================
