================================================================
BERNAUNG INVITATION - PERBAIKAN v26 (redzlan-yani)
================================================================
5 Desember 2026

MASALAH YANG DILAPORKAN
=======================
Setelah klik "Buka Undangan", pada bagian awal undangan tertulis:

    "The Wedding of Yani & Redzlan Redzlan"

Nama "Redzlan" muncul dua kali (terdouble). Pertanyaan: apakah ada
kesalahan mapping nama?

AKAR MASALAH (kenapa nama bisa terdouble)
=========================================
Desain asli tema-minang untuk bagian ini adalah TIGA BARIS BERTUMPUK
(sama seperti halaman demo temanya):

    The Wedding of
    Yani            <- baris 1 (heading e4d73f0)
    &               <- baris 2 (heading 851f9c3)
    Redzlan         <- baris 3 (heading d7081b6)
    #hashtag
    tanggal

1) Bug di mesin pengganti teks admin.js (PASS 1).
   Fungsi buildNormMap menyisipkan "spasi sintetis" pada batas elemen
   blok (h2/p/div). Akibatnya teks tiga heading bertumpuk demo
   ("Yunita" + "&" + "Riyan") TERBACA SEBAGAI SATU FRASA
   "Yunita & Riyan" pada elemen INDUKNYA. Rule heroNames lalu
   mengganti frasa itu pada induk: teks pengganti ditulis ke heading
   pertama, dan heading kedua-ketiga DIKOSONGKAN. Hasilnya halaman
   customer dari build v25 ke atas jadi "Yani & Redzlan" satu baris
   dengan dua heading kosong di bawahnya.

2) Edit manual mengisi heading kosong tadi.
   Saat edit dari Panel Admin (Edit Langsung), heading kosong di bawah
   nama diisi "Redzlan" dan tersimpan di overrides.json. Karena di
   halaman sudah ada "Yani & Redzlan" satu baris, hasil akhirnya:

       The Wedding of
       Yani & Redzlan     <- satu baris (hasil bug no.1)
       Redzlan            <- isi heading kosong (override)
       #yanzlan

   itulah yang tampak seperti "nama terdouble". Bukan salah mapping
   data - data di data.js (Redzlan / Yani) sudah benar sejak awal.

PERBAIKAN DI v26
================
1. assets.bernaung.id/admin.js
   Ditambahkan pengaman di replaceInElement(): kecocokan frasa yang
   menyentuh BATAS BLOK (spasi sintetis antara h2/p/div) sekarang
   DITOLAK. Frasa hanya boleh diganti bila seluruh karakternya ada
   di dalam blok yang sama (atau melintasi <br>, yang memang bagian
   dari satu paragraf - mis. alamat). Dengan ini:

   - Simpan ulang customer dari panel (Daftar Customer -> Edit ->
     Simpan) TIDAK AKAN lagi menggabungkan hero bertumpuk jadi satu
     baris.
   - Regenerasi dari template menghasilkan: Yani / & / Redzlan
     (sudah diuji memakai kode admin.js asli hasil patch).

2. customer/redzlan-yani/index.html
   Hero pasca-buka dikembalikan ke desain 3 baris tema:

       The Wedding of
       Yani
       &
       Redzlan
       #yanzlan
       13 . 01 . 2027

   Tidak ada lagi nama ganda. overrides.json yang sudah ada TIDAK
   PERLU diubah atau dihapus - isi edit "Redzlan" tadi kini sama
   persis dengan teks halaman, jadi tidak berefek apa pun (aman).

YANG TIDAK DIUBAH
=================
- data.js, rsvp.js, Code.gs: tidak disentuh (RSVP sudah berjalan).
- tema-minang/index.html: sudah benar (bertumpuk), tidak diubah.
- Inisial Y|R, galeri, TikTok, footer: semua lolos cek regresi
  (18/18 PASS pada uji otomatis, lihat bawah).

CARA PASANG
===========
1. Ekstrak zip ini.
2. Salin/replace file ke repo GitHub (pertahankan struktur folder):

     customer/redzlan-yani/index.html
     customer/redzlan-yani/data.js
     tema-minang/index.html
     assets.bernaung.id/admin.js

3. Commit + push, tunggu build Vercel selesai.
4. PENTING - sebelum menguji:
   a. Tutup dan buka lagi Panel Admin, lalu HARD REFRESH
      (Ctrl+Shift+R / Cmd+Shift+R). Dari bukti di halaman live
      (blok style "bng-fix" terduplikasi + struktur inisial yang
      rusak lagi), kemungkinan besar panel yang Bapak/Ibu pakai saat
      terakhir menyimpan masih menjalankan admin.js LAMA dari cache
      browser. admin.js v26 harus benar-benar ter-load.
   b. Uji halaman customer di jendela incognito / private agar tidak
      mengambil cache halaman lama.

YANG PERLU DIPERIKSA SETELAH PASANG
===================================
1. Buka /customer/redzlan-yani -> klik "Buka Undangan" -> bagian awal
   harus menampilkan: The Wedding of / Yani / & / Redzlan (tanpa nama
   ganda), hashtag #yanzlan, tanggal 13 . 01 . 2027.
2. Layar sebelum buka: inisial Y|R tetap besar dan berjarak (65px).
3. Our gallery: 12 foto tampil.
4. RSVP: kirim ucapan masuk ke tab "redzlan-yani" di spreadsheet pusat.

CATATAN TEKNIS (bukti pengujian)
================================
- Uji pipeline (kode applyReplacements asli dari admin.js v26 di atas
  template tema-minang): hero pasca-buka = "The Wedding of" / "Yani" /
  "&" / "Redzlan"; cover tetap "Yani & Redzlan" satu baris; semua
  rule utama (heroNames, brideNick, groomNick, brideFull, groomFull,
  title) tetap OK, tidak ada rule baru yang miss.
- Uji runtime Playwright (390px mobile, overrides.json asli live
  diterapkan): 18/18 PASS - inisial Y|R utuh (65px), nama tidak
  terdouble, galeri 12/12 terlihat, TikTok 2 link benar dan tanpa
  residual "@bernaing", RSVP form siap, data.js benar, tanpa
  pageerror fatal.
================================================================
