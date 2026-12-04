============================================================
 BERNAUNG INVITATION — PERBAIKAN v21
 Customer: redzlan-yani (Yani & Redzlan)
 Tema: Minang Elegance (temuwaktu reference)
 Fokus: FOOTER + VERIFIKASI LINK RSVP UNIVERSAL
 (menindaklanjuti laporan Anda: footer merah dihapus, footer
  hitam jadi merah tema, footer tidak masuk area kiri PC,
  dan cek link universal RSVP)
============================================================

>>> RINGKASAN PERUBAHAN <<<

  1. FOOTER ELEMENTOR (LATAR MERAH #5D0505) — DIHAPUS SELURUHNYA
     - Blok <footer data-elementor-id="370686"> beserta wrapper-nya
       dibuang dari customer/redzlan-yani/index.html DAN
       tema-minang/index.html.
     - Link CSS <link .../post-370686.css> (dari /_cdn) ikut dihapus.
     - Aturan CSS lama pendukung footer itu (z-index 1000, sembunyi
       icon-list, warna kredit lagu 7b2afa79) dibuang.
     - WIDGET MUSIK DIKEKALAN: tombol pause/play mengambang
       (#wds-audio-container + <style> animasi + SVG unmute/mute)
       diekstrak dari dalam footer dan diletakkan berdiri sendiri
       (#bng-audio-holder, display:none). Script tombol musik v14
       tetap menemukannya dan memindahkannya ke <body> saat load —
       ikon musik pojok kanan bawah TETAP BERFUNGSI.

  2. FOOTER BERNAUNG UTAMA (footer.py-10) — DIPERBAIKI
     - Latar: hitam (#000) -> MERAH TEMA #5D0505 (warna strip merah
       tema yang sama, dicompare langsung dari screenshot).
     - Teks abu-abu dinaikkan kontrasnya di atas latar merah.
     - Ikon TIKTOK ditambahkan (link @bernaing_inv dari footer lama
       dipertahankan; glyph FA6 \e07b dimuat dari footer.css lokal).
     - POSISI di PC/tablet: kotak footer HANYA di strip kanan
       (margin-left 70% desktop / 60% tablet — persis kolom konten
       tema 2346671d) dengan z-index 9998 (sama dengan kolom konten
       tema). Akibatnya:
         * footer tampil JELAS di ujung bawah scroll (di atas semua
           layer gate),
         * tetapi KOTAK footer tidak pernah masuk/menutup panel
           statis kiri — masalah "footer masuk area kiri PC" selesai.
     - Mobile: full width normal (tetap aktif di tampilan mobile).
     - body diberi latar #5D0505 supaya sela tipis antara section
       penutup dan footer menyatu dengan footer.

  3. RSVP — LINK UNIVERSAL DICEK: RUSAK, KONKRIT:
     - data.js customer memakai URL /dev:
         https://script.google.com/macros/s/AKfycby.../dev
       Endpoint /dev hanya bisa diakses pemilik script (harus login
       Google) -> tamu yang kirim RSVP mendapat halaman login Google,
       bukan data. v21 menggantinya ke /exec di data.js.
     - TES LANGSUNG: endpoint /exec juga masih menolak — Google
       menjawab "您無權存取所要求的文件" = "Anda tidak punya izin
       mengakses dokumen ini". Artinya deployment Apps Script
       belum dibuka untuk PUBLIK.
     - YANG HARUS ANDA LAKUKAN (sekali, di Google Apps Script):
         1. Buka spreadsheet RSVP pusat > Extensions > Apps Script.
         2. Deploy > Manage deployments > ikon pensil pada
            deployment "Web app" (atau New deployment).
         3. Execute as: Me.
         4. Who has access: **Anyone**  <-- kunci perbaikannya.
         5. Deploy, salin URL berakhiran /exec.
         6. Panel Admin > Pengaturan > kolom "URL Apps Script":
            tempel URL /exec tersebut > simpan (dipakai semua
            customer).
       Setelah itu RSVP langsung berfungsi tanpa perubahan kode lagi.
     - BONUS: rsvp.js (aset global) diperbaiki — sebelumnya saat
       server RSVP menolak, form tetap menampilkan "Terima kasih!
       Ucapan Anda sudah terkirim." (sukses PALSU, ucapan tidak
       tersimpan). Sekarang pesannya jujur: "Ucapan BELUM terkirim:
       server RSVP belum aktif..." sehingga tidak ada tamu yang
       menyangka ucapannya sudah masuk.

>>> ISI ZIP v21 (lengkap, siap timpa) <<<

  A. Diperbarui:
     1. customer/redzlan-yani/index.html  (footer + CSS footer baru)
     2. customer/redzlan-yani/data.js     (URL /dev -> /exec)
     3. tema-minang/index.html            (perubahan sama, template)
     4. assets.bernaung.id/rsvp.js        (pesan jujur non-JSON)

  B. File pendukung tema (sama dengan v20, ikut disertakan agar zip
     ini berdiri sendiri — timpa saja, aman):
     5. tema-minang/assets/.../uploads/elementor/css/post-79781.css
     6. tema-minang/assets/.../uploads/2025/07/minang-cover-buka-undangan-lzKzdZ.webp
     7. tema-minang/assets/.../uploads/2025/07/minang-background-nama-VdFX9r.webp
     8. tema-minang/assets/.../uploads/2025/07/fallback-minang-fix-lHWhZB.webp
     9. tema-minang/assets/.../uploads/2024/12/Background-atm1.webp
    10. tema-minang/assets/.../uploads/2025/09/Opening-Minang-Final-Fix.webp

    CATATAN PENTING: pengujian live menunjukkan ke-5 file webp di
    atas masih 403 di bernaunginv.my.id (contoh: Background-atm1
    .webp -> HTTP 403, sedangkan chip-atm1.webp -> 200). Pastikan
    ke-5 file ikut ter-upload ke repo & ter-deploy Vercel — bila
    tidak, sebagian latar desain tema tidak muncul.

>>> CARA DEPLOY <<<

  1. Unzip di root repo bernaunginv (file A menimpa file lama).
  2. git add . && git commit -m "v21 footer + rsvp" && git push
  3. Tunggu Vercel auto-deploy (± 1 menit).
  4. Hard refresh halaman customer (Ctrl+Shift+R / Cmd+Shift+R).
  5. LAKUKAN JUGA langkah izin "Anyone" pada Apps Script (bagian
     RSVP di atas) — ini di luar kode, hanya Anda yang bisa.

>>> HASIL YANG DIHARAPKAN SETELAH DEPLOY <<<

  PC (1280px, setelah klik Buka Undangan, scroll ke paling bawah):
    - Panel statis kiri (cover "Yani & Redzlan") bersih — TIDAK
      lagi tertutup footer.
    - Ujung bawah strip kanan: footer Bernaung LATAR MERAH TEMA
      dengan ikon IG, logo, TikTok, WA, "HUBUNGI KAMI", dan
      "© 2026 Bernaung Invitation." di tengah strip.
    - Tombol musik (pause/play) tetap mengambang di pojok kanan
      bawah dan berfungsi.
  Mobile:
    - Footer merah full width di ujung paling bawah scroll.
  RSVP:
    - Setelah izin Apps Script diubah ke "Anyone": tamu dapat
      mengirim ucapan dan daftar ucapan tampil; jika server belum
      aktif, pesan error yang JUJUR muncul (bukan sukses palsu).

>>> VERIFIKASI YANG SUDAH DILAKUKAN <<<

  - HTML dicek html5lib: seimbang (43 section, 1 footer).
  - Footer 370686 + link CSS-nya hilang total dari kedua file.
  - Widget musik utuh (style + container + 2 tombol SVG).
  - Simulasi CSS final di halaman LIVE (injeksi style + screenshot
    PC 1280x800 di posisi scroll paling bawah): panel kiri bersih,
    footer merah rapi di strip kanan.
  - Render lokal mobile 390x844: footer merah full width di ujung
    bawah scroll.
  - Form RSVP (.bng-rsvp) tetap muncul di atas footer; tombol musik
    dipindah ke body oleh script v14 (parent = body) ✓.

============================================================
