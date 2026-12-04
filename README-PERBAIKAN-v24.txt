============================================================
 BERNAUNG INVITATION — PERBAIKAN v24
 Customer: redzlan-yani + PANEL ADMIN
 Fokus: "Gagal mengirim" RSVP, ucapan nasirin-mila muncul
        di halaman yang salah, data.js balik ke demo/hide
============================================================

>>> HASIL PENGETESAN LANGSUNG (hari ini, ke server Google) <<<

  1. URL /exec Anda MASIH menjawab HALAMAN LOGIN GOOGLE,
     bukan data — untuk GET maupun POST.
     Artinya: deployment Apps Script yang URL-nya terpasang di
     data.js (AKfycbyU3FPfTvd2Wrbaa5XaPJmlvX2UE16gcSbdS47gKlY)
     BELUM terbuka untuk umum. Inilah penyebab "Gagal mengirim,
     periksa koneksi": browser memblokir respons halaman login
     (CORS) sehingga fetch gagal — BUKAN masalah koneksi Anda.

  2. Spreadsheet pusat Anda bisa dibaca publik, dan tab-nya:
     - tab "nasirin-mila"  : ADA, berisi data (Pandhu, Bagus DC, ...)
     - tab "redzlan-yani"  : belum ada isinya
     - tab "RSVP"          : kosong
     Ucapan nasirin-mila tampil di halaman redzlan-yani karena
     rsvp.js LAMA, saat Apps Script tidak bisa dihubungi, jatuh
     membaca gid=0 (tab pertama) — dan tab pertama spreadsheet
     Anda adalah data nasirin-mila. Ini kebocoran data antar
     customer.

  3. PENTING — data.js redzlan-yani yang LIVE SEKARANG sudah
     berubah lagi menjadi:
        "mode": "demo", appscript: ".../DISABLED/exec", hide: true
     (tercatat di-regenerate lewat panel pada 16:56). Ini bug
     "auto true hide" yang lama: browser Anda menjalankan
     admin.js LAMA dari cache saat menekan BUAT UNDANGAN.
     Akibatnya RSVP di halaman hidden total. ZIP v24 MEMULIHKAN
     data.js yang benar (mode sheet + URL /exec + hide false).

>>> YANG DIPERBAIKI DI v24 <<<

  A. rsvp.js — TAB TIDAK BOLEH DICAMPUR (fix ucapan salah halaman):
     Customer dengan slug HANYA membaca tab miliknya sendiri
     (tab bernama slug). Tidak lagi jatuh ke tab "RSVP" umum
     atau gid=0. Jadi:
       - halaman redzlan-yani  -> hanya tab "redzlan-yani"
         (selama tabnya kosong: "Belum ada ucapan. Jadilah
         yang pertama!" — WAJAR, bukan rusak)
       - halaman nasirin-mila  -> hanya tab "nasirin-mila"
         (tetap tampil, karena tabnya ada isinya)
     Tab "redzlan-yani" otomatis terbentuk + terisi saat tamu
     pertama mengirim RSVP lewat deployment yang sudah publik.

  B. rsvp.js — PESAN ERROR JUJUR DAN MENUNTUN:
     - Kalau server menjawab halaman login / diblokir browser:
       pesan berisi langkah perbaikan (Execute as = Me,
       Who has access = ANYONE, klik Deploy) + tes cepat:
       buka URL /exec di jendela incognito — harus tampil teks
       status, bukan halaman login Google.
     - Kalau Apps Script menjawab error "getActiveSpreadsheet
       null": pesan menuntun bahwa script harus dipasang dari
       DALAM spreadsheet pusat (Extensions > Apps Script),
       bukan project Apps Script terpisah.

  C. PANEL ADMIN — PERISAI BIAR TIDAK RUSAK LAGI:
     - admin.html kini menampilkan BADAN VERSI MERAH "v24"
       di header, di samping tombol Keluar. Kalau badge itu
       tidak terlihat = browser masih menjalankan panel lama
       -> JANGAN regenerate; hard refresh dulu (Ctrl+Shift+R)
       atau tutup tab lalu buka panel lagi.
     - admin.js dimuat dengan ?v=24 (anti-cache).
     - PERISAI GENERATE: bila customer lama tercatat "sheet"
       di data.js, tombol BUAT UNDANGAN TIDAK AKAN menurunkan
       ke demo/hide walau form bermasalah — nilainya dipulihkan
       dari data.js dan muncul toast
       "RSVP customer ini dipulihkan ke Google Spreadsheet".
     - Bila URL Apps Script kosong di form maupun Pengaturan
       tapi data.js punya URL nyata, URL itu dipakai lagi.

  D. DATA.JS DIPULIHKAN (customer/redzlan-yani/data.js):
        mode: "sheet", hide: false,
        appscript: https://script.google.com/macros/s/AKfycbyU3FPfTvd2Wrbaa5XaPJmlvX2UE16gcSbdS47gKlY/exec
        sheet: link spreadsheet pusat
     Begitu zip ini di-deploy, halaman redzlan-yani langsung
     menampilkan form RSVP lagi tanpa perlu regenerate.

>>> YANG MASIH ANDA LAKUKAN DI GOOGLE (SEKALI) <<<

  Kunci semuanya: deployment harus "Anyone". Ceklis presisi:
  1. Buka spreadsheet pusat > Extensions > Apps Script.
  2. Pastikan isinya Code.gs versi pusat (file di zip ini —
     yang membaca parameter "slug" dan membuat tab per customer).
     Kalau masih kode lain: ganti, Save.
  3. Klik Run sekali (authorize bila diminta: Review permissions
     > Allow) supaya izin OAuth aktif.
  4. Deploy > Manage deployments > ikon PENSIL pada deployment
     yang URL-nya = URL yang terpasang di data.js (AKfycbyU3FP...).
     - Execute as: Me
     - Who has access: ANYONE  (bukan "Anyone with Google account")
     - klik DEPLOY.
     Kalau Anda tadinya membuat DEPLOYMENT BARU: URL-nya pasti
     BERBEDA ID-nya. Salin URL /exec yang baru itu >
     Panel Admin > Pengaturan > "URL Apps Script RSVP Pusat" >
     SIMPAN PENGATURAN. (data.js customer akan mengikuti saat
     regenerate berikutnya; zip ini sudah membawa URL yang benar.)
  5. TES CEPAT (paling penting): buka URL /exec di JENDELA
     INCOGNITO (tanpa login Google).
     - Muncul teks {"status":...} -> BERHASIL, tamu bisa kirim.
     - Masih halaman login Google -> izin belum pas; ulangi
       langkah 4 pada deployment yang benar.

>>> ISI ZIP v24 (timpa di root repo) <<<

  1. assets.bernaung.id/rsvp.js        (tab per-slug + pesan jujur)
  2. assets.bernaung.id/admin.js       (badge v24 + perisai generate)
  3. assets.bernaung.id/admin.html     (badge v24 + ?v=24)
  4. assets.bernaung.id/theme-map.json (tidak berubah, ikut agar lengkap)
  5. admin.html                        (sama dengan no. 3)
  6. customer/redzlan-yani/data.js     (DIPULIHKAN: sheet + /exec + hide false)
  7. customer/redzlan-yani/index.html  (TikTok @bernaung.inv + rsvp.js?v=24)
  8. tema-minang/index.html            (sama, untuk template)
  9. Code.gs                           (referensi deploy Apps Script pusat)

>>> CARA DEPLOY <<<

  1. Unzip di root repo bernaunginv (timpa file lama).
  2. git add . && git commit -m "v24 rsvp tab+pesan jujur, perisai panel, pulihkan data.js" && git push
  3. Tunggu deploy Vercel selesai.
  4. HP/PC halaman undangan: tutup tab lalu buka lagi (hard refresh).
  5. Panel admin: TUTUP SEMUA TAB PANEL, buka lagi, cek badge
     merah "v24" di header SEBELUM mengapa-apakan.

>>> HASIL YANG DIHARAPKAN <<<

  - Halaman redzlan-yani: form RSVP tampil, daftar ucapan
    "Belum ada ucapan" (tabnya memang belum ada isinya — bukan
    rusak), TIDAK ADA lagi ucapan nasirin-mila di halaman ini.
  - Halaman nasirin-mila: ucapan lamanya tetap tampil normal.
  - Setelah izin ANYONE aktif + tes kirim 1 ucapan:
    tab "redzlan-yani" muncul otomatis di spreadsheet pusat,
    ucapan masuk ke sana, daftar ucapan di halaman langsung
    menampilkan ucapan tersebut.
  - Kalau kirim masih gagal: baca pesannya sekarang — pesan v24
    menyebutkan persis langkah "Anyone" + tes incognito.

>>> VERIFIKASI YANG SUDAH DILAKUKAN (browser lokal) <<<

  - 8 skenario rsvp.js diuji dengan server tiruan: kebocoran
    tab nasirin TIDAK terjadi lagi (0 fetch ke tab umum/gid saat
    slug ada); tampil dari tab slug bila ada isi; pesan error
    jujur muncul untuk respons login/CORS; kirim sukses dan
    pesan error Apps Script ditampilkan dengan saran tambahan.
  - Halaman customer penuh: TikTok 2-2 benar (@bernaung.inv),
    Instagram tidak berubah, gap Y|R tetap 68px, footer mobile
    merah tema tampil (tinggi 244px, tidak tertutup).
  - Panel: badge "v24" tampil, langkah 9 ada, mode default
    "Google Spreadsheet", 0 error JS.
  - data.js & admin.js: lolos node --check.
============================================================
