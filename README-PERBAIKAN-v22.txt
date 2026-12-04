============================================================
 BERNAUNG INVITATION — PERBAIKAN v22
 Customer: redzlan-yani (Yani & Redzlan) + PANEL ADMIN + TEMPLATE
 Fokus: inisial Y|R cover, footer mobile, panel admin
 (spreadsheet/RSVP auto), regenerate tidak rusak lagi,
 dan link Apps Script /dev
============================================================

>>> RINGKASAN MASALAH YANG ANDA LAPORKAN <<<

  1. "Geser inisial Y R di sesi sebelum klik buka undangan,
     disamakan dengan sesi Y R di we found our love — tidak
     terlalu rapat dan tidak berjauhan juga."
  2. "Footer malah tidak muncul saat dibuka di handphone."
  3. Spreadsheet: "panel admin kehilangan link spreadsheet dan
     sistem lock untuk mengubah/mengunci saat simpan perubahan",
     "RSVP akan hide di data.js seperti auto true hide",
     "di panel admin sudah tidak ada pilihan RSVP demo atau
     spreadsheet — keinginan saya auto spreadsheet tapi malah eror".
  4. Tema Minang saat diedit lewat panel: "our gallery tidak
     keluar, logo bank kembali menjadi logo demo, inisial
     kembali berjauhan / pojok ke pojok di We Found Our Love".

>>> AKAR MASALAH (DICEK LANGSUNG DI KODE & LIVE) <<<

  A. DATA.JS RUSAK (penyebab utama "RSVP hide"):
     file customer/redzlan-yani/data.js berisi TANDA KONFLIK GIT
     (<<<<<<< HEAD ... >>>>>>>) dan satu koma hilang di gift 2.
     Akibatnya file GAGAL di-parse -> BERNAUNG_DATA tidak pernah
     ada -> RSVP menganggap mode kosong dan menyembunyikan widget.
     v22 menulis ulang data.js: valid, mode "sheet", URL /exec,
     hide false, 2 rekening BCA lengkap dengan bank.

  B. ADMIN.HTML VERSI LAMA TANPA FORM RSVP:
     admin.js versi baru membaca 6 elemen form (c_rsvpMode,
     sheetFields, c_appscript, c_sheet, c_extra, custMini) yang
     TIDAK ADA di admin.html -> setiap simpan menulis
     rsvp: { mode: demo, hide: true } = persis "auto true hide"
     yang Anda alami, dan pilihan demo/spreadsheet menghilang.
     v22 membangun ulang form: section 9 "RSVP & SPREADSHEET"
     (pilihan Google Spreadsheet default / Tanpa RSVP demo) +
     section 10 "Penggantian Tambahan" + kolom Judul Situs +
     Teks Orang Tua Gabungan (pria & wanita) + kotak daftar
     customer mini. Semua ID yang dibaca admin.js kini ada (dicek
     otomatis: 0 hilang).

  C. AUTO SPREADSHEET (keinginan Anda, sekarang berlaku):
     - Metode RSVP default = Google Spreadsheet.
     - Kolom URL Apps Script & Link Spreadsheet terisi OTOMATIS
       dari tab Pengaturan (URL Apps Script RSVP Pusat + kolom
       Link Spreadsheet — kolom sheet sekarang ikut tersimpan,
       sebelumnya hanya URL Apps Script yang tersimpan).
     - Saat edit customer lama yang tercatat "demo" karena bug
       panel lama: mode otomatis dinaikkan ke "sheet", dan URL
       terbaik diambil dari data.js customer (sumber paling akurat).
     - Katalog lama tidak perlu diapa-apakan.

  D. REGENERATE TIDAK RUSAK LAGI (gallery/logo/inisial):
     - TAG data.js DIREMAP SALAH: remapPaths memindahkan
       <script src="data.js"> menjadi /tema-minang/data.js (404)
       sehingga halaman hasil regenerate kehilangan data customer
       -> RSVP hilang. Kini data.js dikecualikan (tetap relatif,
       selalu memuat data customer).
     - LOGO BANK: theme-map tema-minang belum punya slot logo
       (demo: BCA.png + bni.png). Ditambahkan gift1Logo/gift2Logo
       + form punya kolom Logo Bank (datalist nama bank) + sistem
       mengisi logo OTOMATIS dari nama bank ke logo lokal
       /assets.bernaung.id/bank/ (BCA, BRI, BNI, Mandiri, BSI,
       SeaBank, DANA, GOPAY, OVO, QRIS, dll). Saat edit, logo juga
       dibaca balik dari data.js. Hasil regenerate: 2 rekening
       tampil logo BCA, bukan logo demo (dicek di pratinjau: 0
       gambar bni.png tersisa, 2 logo BCA).
     - INISIAL: theme-map tema-minang kini punya "initialSlots":
       ["5bbacfd","906d14c"] — inisial cover diisi otomatis dari
       huruf pertama nama panggilan (Yani->Y, Redzlan->R), aman
       untuk customer tema-minang berikutnya (huruf tunggal tidak
       bisa diganti lewat frasa teks karena berbahaya).
     - GALERI: mapping fotoGallery1-12 sudah ada di theme-map dan
       sudah DIVERIFIKASI di pratinjau: 12 foto customer
       (galeri-1..12) tampil, bukan foto demo Bali.

  E. FOOTER TIDAK MUNCUL DI HP (penyebab teknis):
     kolom konten tema memakai position:relative + z-index 9998
     (elementor-element-2346671d). Footer lama position:static +
     z-index auto -> di mobile footer TERTUTUP section penutup
     (terbukti via elementsFromPoint: yang tampak di 244px teratas
     adalah section tema, bukan footer). v21 hanya memberi
     z-index di PC/tablet. v22: position:relative + z-index 9998
     berlaku di SEMUA viewport -> mobile full width muncul jelas
     di ujung bawah scroll; PC/tablet tetap strip kanan (margin
     70%/60%) persis seperti versi yang sudah Anda suka.

  F. INISIAL Y|R COVER (rapat menempel pemisah):
     diukur langsung: gap Y->R = 0px (Y dan R menempel pembatas).
     v22 memberi jarak sedang: 34px tiap sisi (24px di mobile) ->
     hasil ukur: gap 68px, satu grup di tengah, serasa dengan
     layout "We Found Our Love" yang lapang. Diterapkan di halaman
     customer DAN di template (supaya regenerate tetap benar).

  G. LINK UNIVERSAL RSVP (AKfycby.../dev):
     - /dev = deployment "development" Apps Script: HANYA bisa
       dibuka pemilik script (wajib login Google) -> tamu dapat
       halaman login, bukan data. INI BUKAN LINK UNTUK TAMU.
     - Tes /exec hari ini masih menolak: Google menjawab
       "您無權存取所要求的文件" = "Anda tidak punya izin mengakses
       dokumen ini" -> deployment belum dibuka publik.
     - Yang harus Anda lakukan (sekali, di Google Apps Script):
       1. Buka spreadsheet RSVP pusat > Extensions > Apps Script.
       2. Deploy > Manage deployments > ikon pensil pada
          deployment "Web app" (atau New deployment).
       3. Execute as: Me.
       4. Who has access: **Anyone**   <-- kunci perbaikannya.
       5. Deploy > salin URL berakhiran /exec.
       6. Panel Admin > Pengaturan > kolom "URL Apps Script RSVP
          Pusat": tempel URL /exec, dan kolom "Link Google
          Spreadsheet RSVP Pusat": tempel alamat spreadsheetnya
          > SIMPAN PENGATURAN. URL ini otomatis dipakai semua
          customer saat membuat/mengedit undangan.
     - File Code.gs (versi pusat, 1 spreadsheet untuk semua
       customer, 1 tab per slug) sudah ada di repo — tidak perlu
       diubah, cukup ditempel/di-deploy ulang bila belum.

>>> ISI ZIP v22 (timpa di root repo) <<<

  1. admin.html                          (form panel v22 — section 9 RSVP, 10 Penggantian Tambahan, Judul Situs, Orang Tua Gabungan, custMini, cache ?v=22)
  2. assets.bernaung.id/admin.html       (salinan sama, agar kedua lokasi konsisten)
  3. assets.bernaung.id/admin.js         (auto-spreadsheet, backfill data.js & logo, initialSlots, fix remap data.js, simpan kolom Link Spreadsheet)
  4. assets.bernaung.id/theme-map.json   (tema-minang: +gift1Logo/gift2Logo, +initialSlots)
  5. customer/redzlan-yani/index.html    (footer mobile + jarak inisial Y|R)
  6. customer/redzlan-yani/data.js       (DITULIS ULANG: valid, mode sheet, /exec, hide false)
  7. tema-minang/index.html              (perubahan sama utk template — regenerate ikut benar)
  8. Code.gs                             (tidak berubah — referensi deploy Apps Script)

  CATATAN: rsvp.js versi v21 (pesan error jujur) sudah ada di
  repo Anda — tidak diubah di v22.

>>> CARA DEPLOY <<<

  1. Unzip di root repo bernaunginv (timpa file lama).
  2. PENTING — JANGAN gabungkan data.js secara manual kalau git
     menampilkan konflik: pilih SALAH SATU versi utuh (pakai
     versi dari zip ini) lalu hapus tanda <<<<<<< / ======= /
     >>>>>>>. Konflik yang di-commit tanpa diselesaikan adalah
     penyebab RSVP rusak kali ini.
  3. git add . && git commit -m "v22 panel+footer+inisial+datajs" && git push
  4. Tunggu deploy selesai, lalu:
     - Panel admin: Ctrl+Shift+R (hard refresh) — form RSVP akan
       muncul lagi di langkah 9.
     - Halaman customer: Ctrl+Shift+R / hard refresh di HP.
  5. Lakukan langkah "Who has access: Anyone" di Apps Script
     (bagian G di atas) dan isi URL /exec di tab Pengaturan.

>>> HASIL YANG DIHARAPKAN <<<

  Cover (sebelum buka undangan):
    - "Y | R" berjarak sedang di tengah (68px), tidak rapat dan
      tidak pojok ke pojok, serasa dengan section We Found Love.
  Mobile (setelah buka undangan, scroll paling bawah):
    - Footer merah tema (#5D0505) FULL WIDTH terlihat jelas:
      ikon IG, logo, TikTok, WA, HUBUNGI KAMI, © 2026 Bernaung
      Invitation. (sebelumnya tertutup section penutup)
  PC:
    - Tidak berubah dari versi yang sudah Anda suka: panel kiri
      bersih, footer merah hanya di strip kanan.
  Panel Admin:
    - Langkah 9 "RSVP & SPREADSHEET" tampil: metode Google
      Spreadsheet (default) / Tanpa RSVP (demo).
    - URL Apps Script + Link Spreadsheet terisi otomatis dari
      Pengaturan; edit customer lama otomatis naik ke mode sheet.
    - Edit redzlan-yani -> BUAT UNDANGAN: judul, nama, tanggal,
      alamat, 12 foto galeri, 2 rekening BCA (logo BCA), inisial
      Y|R, musik customer — semua tetap ada (diverifikasi di
      pratinjau: 0 teks demo tersisa).
    - SIMPAN PENGATURAN tetap mengunci kolom seperti sebelumnya
      (sistem lock Pengaturan tidak hilang — bagian yang hilang
      sebelumnya adalah FORM RSVP di tab Customer Baru).
  RSVP:
    - data.js valid + mode sheet + hide false -> widget RSVP tampil.
    - Setelah izin "Anyone": tamu bisa mengirim ucapan dan
      ucapan masuk ke tab "redzlan-yani" di spreadsheet pusat.
      Sampai izin diaktifkan, pesan error jujur tampil (bukan
      sukses palsu).

>>> VERIFIKASI YANG SUDAH DILAKUKAN <<<

  - data.js: node --check valid; BERNAUNG_DATA terbaca
    (mode sheet, hide false, 2 gift, URL /exec).
  - admin.js: node --check valid; audit ID otomatis: 0 ID hilang.
  - Panel dijalankan sungguhan (browser lokal): login -> Daftar
    Customer -> Edit redzlan-yani: mode=sheet, URL /exec terisi,
    link spreadsheet terisi, 12 baris galeri, logo BCA terisi.
  - PRATINJAU UNDANGAN (mesin generate v22): judul "Yani &
    Redzlan", inisial Y|R, 12 foto galeri customer, 2 logo BCA
    (0 bni.png), nama gift terganti, tanggal Rabu 13 Januari 2027,
    musik customer, footer ada, teks demo (Yunita/Riyan/Anita
    Safitri/Auditorium) = 0 tersisa.
  - Halaman customer lokal (390x844): footer merah terlihat di
    ujung bawah scroll (position:relative z-index 9998 aktif).
  - Halaman customer lokal (1280x800): footer strip kanan persis
    v21 — tidak ada perubahan di PC.
  - Cover: gap Y->R 68px (sebelumnya 0px).

============================================================
