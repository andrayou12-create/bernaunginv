============================================================
 BERNAUNG INVITATION — PERBAIKAN v23
 Customer: redzlan-yani + TEMPLATE tema-minang
 Fokus: link TikTok footer -> @bernaung.inv
        + jawaban RSVP spreadsheet (tab per customer)
============================================================

>>> ISI PERBAIKAN v23 <<<

  1. LINK TIKTOK FOOTER -> https://www.tiktok.com/@bernaung.inv
     Ada 2 ikon TikTok di halaman dan KEDUANYA salah arah:

     a. Ikon TikTok di baris ikon sosial tema (Elementor,
        dekat ikon Instagram & tautan bernaunginv.my.id):
        sebelumnya justru mengarah ke INSTAGRAM
        (https://www.instagram.com/bernaung.inv/) — copy-paste
        dari ikon Instagram. Kini diarahkan ke TikTok.

     b. Ikon TikTok di footer Bernaung (baris ikon IG, logo,
        TikTok, WhatsApp): sebelumnya ke
        https://www.tiktok.com/@bernaing_inv/ (salah ketik:
        "bernaing_inv" bukan "bernaung.inv"). Kini benar.

     Diterapkan di 2 file (masing-masing 2 tempat, total 4):
       - customer/redzlan-yani/index.html
       - tema-minang/index.html  (template — supaya undangan
         customer berikutnya yang di-generate dari panel juga
         otomatis benar, tidak balik ke link lama)
     Ikon Instagram TIDAK diubah — tetap benar ke
     instagram.com/bernaung.inv.

  2. RSVP redzlan-yani -> GOOGLE SPREADSHEET, TAB "redzlan-yani"
     Jawaban pertanyaan Anda: TIDAK PERLU ganti link sheet
     setiap ganti customer. Sistemnya sudah dirancang persis
     seperti keinginan Anda:

     - SATU spreadsheet pusat:
       https://docs.google.com/spreadsheets/d/18tg1qPQOiV_0HrnKWHd7pvU_FLov_6v8yBDYNdtxDvw
       (link yang sudah Anda tempel di data.js / Pengaturan)

     - SATU URL Apps Script untuk SEMUA customer:
       https://script.google.com/macros/s/AKfycbyU3FPfTvd2Wrbaa5XaPJmlvX2UE16gcSbdS47gKlY/exec
       (disimpan sekali di Panel Admin > Pengaturan, otomatis
       terbawa ke semua customer baru & lama — sudah diverifikasi
       di kode admin.js: updateRsvpFields() + rsvpBackfillFromDataJS())

     - TAB per customer DIBUAT OTOMATIS:
       rsvp.js mengirim slug customer (dari data.js, mis.
       "redzlan-yani") pada setiap kiriman RSVP. Code.gs di
       Apps Script menerima slug itu dan menyimpan ke tab
       bernama sama — kalau tabnya belum ada, tab LANGSUNG
       DIBUAT otomatis pada RSVP pertama (lengkap dengan header
       Waktu/Nama/Kehadiran/Ucapan dan format tabel).
       Customer berikutnya (mis. "nasirin-mila") otomatis dapat
       tab "nasirin-mila" di spreadsheet YANG SAMA.

     - Tampilkan daftar ucapan juga per tab: rsvp.js membaca
       tab slug dulu; bila tab kosong/belum ada, jatuh ke tab
       "RSVP" umum lalu ke gid pertama (fallback gviz publik).

     Hasil pengetesan HARI INI (langsung ke server Google):
       - Spreadsheet pusat: bisa dibaca publik (gviz OK).
       - Tab "redzlan-yani": BELUM ADA — wajar, karena tab
         baru muncul otomatis begitu ada RSVP pertama masuk
         lewat deployment Apps Script. Tidak perlu dibuat manual.
       - Tab pertama (gid 0): sudah berisi header
         Waktu/Nama/Kehadiran/Ucapan + beberapa ucapan uji.
       - URL /exec: MASIH menampilkan halaman login Google
         saat diakses tanpa login -> artinya deployment Apps
         Script BELUM dibuka publik. Ini satu-satunya langkah
         yang masih ada di sisi Anda (lihat di bawah).

>>> YANG MASIH PERLU ANDA LAKUKAN (SEKALI SAJA, DI GOOGLE) <<<

  Supaya tamu bisa MENGIRIM ucapan (dan tab "redzlan-yani"
  otomatis terbentuk pada kiriman pertama):

  1. Buka spreadsheet RSVP pusat > Extensions > Apps Script.
  2. Deploy > Manage deployments > ikon pensil pada deployment
     "Web app".
  3. Execute as: Me.
  4. Who has access: **Anyone**   <-- kunci perbaikannya
     (bukan "Anyone with Google account").
  5. Deploy > pastikan URL berakhiran /exec (bukan /dev).
  6. Panel Admin > Pengaturan > "URL Apps Script RSVP Pusat":
     tempel URL /exec; "Link Google Spreadsheet RSVP Pusat":
     tempel link spreadsheet > SIMPAN PENGATURAN.
  7. Kalau kode di Apps Script masih kode lama (bukan Code.gs
     versi pusat yang membaca parameter slug): ganti isinya dengan
     file Code.gs dari zip ini > Save > Deploy ulang (versi baru).

  Sampai langkah 4 dilakukan: daftar ucapan tetap tampil (rsvp.js
  membaca langsung dari spreadsheet via gviz), tetapi pengiriman
  baru akan menampilkan pesan jujur "belum aktif" — bukan sukses
  palsu.

>>> ISI ZIP v23 (timpa di root repo) <<<

  1. customer/redzlan-yani/index.html   (link TikTok diperbaiki)
  2. tema-minang/index.html             (link TikTok diperbaiki)
  3. admin.html                         (v22 — sama, ikut agar zip lengkap)
  4. assets.bernaung.id/admin.html      (v22 — sama)
  5. assets.bernaung.id/admin.js        (v22 — sama)
  6. assets.bernaung.id/theme-map.json  (v22 — sama)
  7. customer/redzlan-yani/data.js      (v22 — sama, mode sheet + URL /exec)
  8. Code.gs                            (referensi deploy Apps Script pusat)

>>> CARA DEPLOY <<<

  1. Unzip di root repo bernaunginv (timpa file lama).
  2. git add . && git commit -m "v23 tiktok footer + rsvp tab" && git push
  3. Tunggu deploy Vercel selesai, lalu hard refresh
     (Ctrl+Shift+R di PC; di HP tutup tab lalu buka lagi).

>>> VERIFIKASI YANG SUDAH DILAKUKAN (browser lokal) <<<

  - Ikon TikTok Elementor (customer): href =
    https://www.tiktok.com/@bernaung.inv  (dicek via DOM).
  - Ikon TikTok footer Bernaung (customer): href sama (dicek via DOM).
  - Sisa link salah ("bernaing"): 0 di seluruh halaman.
  - Ikon Instagram: tetap https://www.instagram.com/bernaung.inv/ (benar).
  - Template tema-minang: 2 perbaikan sama sudah diterapkan.
  - REGRESI v22 aman: gap inisial Y|R cover tetap 68px; footer
    mobile tampil (tinggi 244px, tidak tertutup section, warna
    tema #5D0505); widget RSVP tetap tampil dan daftar ucapan
    terbaca dari spreadsheet (fallback gviz).
============================================================
