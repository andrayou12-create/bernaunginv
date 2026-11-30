FIX FOOTER TEMA MINANG — Hapus Footer Elementor Berlebih
=========================================================

MASALAH:
Ada DUA footer yang tumpang tindih:
1. Footer bernaung standar (injected oleh generator) — logo bulat + HUBUNGI KAMI + social
2. Footer Elementor Temu Waktu (masih ada di template) — Musik Undangan + logo + social + copyright

FIX:
Hapus section footer Elementor (619 baris) dari tema-minang/index.html.
Section yang dihapus berisi:
- Logo Temu Waktu (loading-bernaung.jpeg)
- "Made with ❤️ by Bernaung Invitation"
- Social icons (WA, IG, TikTok, Link)
- "Musik Undangan" icon box
- Copyright text
- Animation CSS/JS (revealElements, fade-in, zoom-in, dll)

Yang TETAP ADA:
- jQuery CDN ✓
- Favicon Bernaung ✓
- Gallery 12 foto ✓
- RSVP form (ev-rsvp) ✓
- Bernaung footer (injected oleh generator saat generate customer)

SETELAH UPLOAD:
1. Upload tema-minang/index.html ke repo (overwrite)
2. Commit + Push
3. Regenerate customer redzlan-yani:
   Panel → Daftar Customer → EDIT → BUAT UNDANGAN
4. Footer akan hanya menampilkan bernaung standar:
   - Logo bulat Bernaung
   - "HUBUNGI KAMI"
   - Social icons (WA, IG)
   - "© 2026 Bernaung Invitation"
   Tidak ada lagi "Musik Undangan" atau double footer.
=========================================================
