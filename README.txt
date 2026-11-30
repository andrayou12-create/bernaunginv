RESTORE FOOTER TEMA MINANG — Fix "KENAPA JADI HILANG SEMUA?"
================================================================

MASALAH:
  bernaung-footer-fix.zip (sebelumnya) menghapus 619 baris dari
  tema-minang/index.html, TERMASUK:
    - revealElements JS + CSS animasi (.zoom-in, .muncul-atas,
      .muncul-bawah, .muncul-kiri, .muncul-kanan, .fade-in,
      .zoom-out, dan varian *2 + .active)
    - Footer Bernaung (logo, "Made with by Bernaung Invitation",
      social icons, copyright)
    - RSVP barcode tracking JS

  Akibatnya: banyak section yang punya class `muncul-atas`,
  `zoom-in`, dll. JADI TIDAK TERLIHAT karena Elementor CSS
  (post-79781.css) set opacity:0 untuk class-class itu,
  tapi JS yang tambah class `.active` (untuk reveal) sudah dihapus.
  => "KENAPA JADI HILANG SEMUA?" — hampir semua isi halaman
  setelah klik "Buka Undangan" jadi invisible.

FIX (zip ini):
  Pakai basis bernaung-revert-footer.zip (yang masih punya animasi
  + footer utuh), lalu hapus HANYA widget "Musik Undangan"
  (elementor-widget-icon-box, data-id="7b2afa79") — itulah bagian
  yang aslinya bikin footer layout jadi abnormal.

  Yang TETAP ADA setelah fix ini:
    - revealElements JS + CSS animasi  (section jadi terlihat lagi) ✓
    - Bernaung logo (loading-bernaung.jpeg) ✓
    - "Made with by Bernaung Invitation" heading ✓
    - Social icons (Instagram, TikTok, Link) ✓
    - Copyright "© 2026 Bernaung Invitation" ✓
    - RSVP barcode tracking JS ✓
    - jQuery CDN, favicon Bernaung, gallery 12 foto, ev-rsvp form ✓

  Yang DIHAPUS:
    - Widget "Musik Undangan" icon-box (data-id="7b2afa79")
      — hapus icon music + label "Musik Undangan" dari footer
      — TIDAK menghapus fitur musik background (audio#song) di
        halaman utama; tombol "Buka Undangan" tetap play audio.

UPLOAD:
  1. Extract zip ini.
  2. Upload tema-minang/index.html ke repo (overwrite file yang
     sekarang dipakai di live site).
  3. Commit + Push via GitHub Desktop.
  4. Tunggu GitHub Pages rebuild (~1-2 menit).
  5. Hard refresh halaman: https://bernaunginv.my.id/tema-minang/index.html
     (Ctrl+Shift+R / Cmd+Shift+R) untuk bypass cache.
  6. Klik "Buka Undangan" — section-section (Akad Nikah, Resepsi,
     Our Story, Gallery, RSVP, dst) harusnya terlihat semua saat
     di-scroll, dan footer Bernaung tampil di bagian bawah.

VERIFIKASI (opsional, via View Source di browser):
  - Cari "revealElements" — harus KETEMU.
  - Cari "Musik Undangan" — harus TIDAK KETEMU.
  - Cari "Made with" — harus KETEMU.
================================================================
