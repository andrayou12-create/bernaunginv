================================================================
BERNAUNG INVITATION - PERBAIKAN REDZLAN-YANI (v14)
================================================================

File yang diubah (cukup salin-timpa ke repository / hosting):
  1. customer/redzlan-yani/index.html   (halaman utama - perbaikan total)
  2. customer/redzlan-yani/data.js      (data acara + rekening)
  3. customer/redzlan-yani/overrides.json (teks edit + section tersembunyi)

----------------------------------------------------------------
DAFTAR PERBAIKAN
----------------------------------------------------------------

1. BACKGROUND MINANG KEMBALI (sesuai tema asli Minang Elegance)
   - Struktur HTML diperbaiki: tag penutup </div>/<section> yang hilang
     akibat migrasi dikembalikan persis seperti tema asli
     (3 titik: setelah ikon Musik Undangan, sebelum container musik,
      sebelum section sticky).
   - Section sticky "The Wedding of" (6f21f9) dikembalikan ke level <body>
     seperti rendering tema asli, sehingga tampilan PC menjadi:
     kiri 70% putih bersih + kanan 30% kartu cover foto pasangan.
   - Kartu cover, cover mobile, section video, "We Found Love",
     kartu amplop, dan section penutup kembali memakai latar desain tema.

2. FOTO MEMPELAI & OUR GALLERY PAKAI /customer/redzlan-yani/foto/
   - Slot foto pasangan demo tema (Minang-12/Minang-8) diganti foto customer:
       cover.jpg  -> kartu cover, cover mobile, fallback video,
                     kartu amplop, section penutup
       berdua.jpg -> backdrop kanan/kiri, section "We Found Love"
   - Foto mempelai (mempelai-pria.jpg / mempelai-wanita.jpg),
     foto love story (berdua.jpg) dan 12 foto Our Gallery tetap
     memakai file /customer/redzlan-yani/foto/
   - Lightbox galeri kini membuka foto customer (sebelumnya masih
     menunjuk foto demo di hi.inviee.id)

3. MUSIK TIDAK DOUBLE LAGI + TOMBOL PAUSE/PLAY MUNCUL
   - Penyebab musik ganda: halaman live memuat DUA <audio id="song">
     (music.mp3 + "Kasetyan Jati.mpeg" dari tema jawa). Sekarang hanya
     ada SATU audio: /customer/redzlan-yani/music.mp3 (Malam Bainai -
     Genta Haramain).
   - Tombol musik mengambang bawaan tema (pojok kanan bawah, ikon berputar)
     diaktifkan kembali + diberi handler play/pause yang bekerja,
     selalu terlihat di atas semua layer (z-index 99999).
   - Klik tombol = play/pause musik; ikon otomatis berganti.

4. DETAIL ACARA SESUAI WEDDING DETAILS FORM
   - Akad Nikah   : Rabu, 13 Januari 2027, 08.00 WIB
                    Rumah Mempelai Wanita
   - Resepsi      : Rabu, 13 Januari 2027, 10.00 WIB
                    Rumah Mempelai Pria
   - Alamat       : Dusun Tempel Sari RT 01/RW 03, Desa Muntung,
                    Kecamatan Candiroto, Kabupaten Temanggung, Jawa Tengah
   - Tombol Google Maps (3x) diarahkan ke link maps yang sudah ada
   - Tanggal di countdown, save-the-date, kartu acara, kartu QR,
     Google Calendar, dan judul halaman semua diperbarui ke 13-01-2027
   - Amplop digital (Wedding Gift):
       BCA 7112121237 a.n. Redzlan Malindo  (tombol Copy)
       BCA 7112125160 a.n. Sri Handayani    (tombol Copy)
     Section amplop kini TAMPAK langsung seperti tema asli
     (sebelumnya tersembunyi dan kartunya kolaps 0 piksel).
   - Section yang tetap disembunyikan (datanya tidak ada di form):
     Live Streaming, Dress Code, Ngunduh Mantu, Gift Registry/Kirim Kado

5. PERBAIKAN URL ASSET YANG 404
   - 117 sticker ucapan, slideshow penutup, animasi lottie burung,
     dan script image-compression kini menunjuk file lokal yang benar
     (/tema-minang/assets/...)
   - Video motion & animasi burung memakai URL absolut persis
     seperti tema referensi

----------------------------------------------------------------
CARA DEPLOY
----------------------------------------------------------------
1. Timpa 3 file di atas ke repository GitHub (folder yang sama).
2. Tunggu Vercel selesai deploy (1-2 menit).
3. Hard-refresh halaman customer/redzlan-yani (Ctrl+Shift+R).
4. Cek: cover PC (kiri putih, kanan foto), klik BUKA UNDANGAN,
   tombol musik pojok kanan bawah, kartu acara Rabu 13 Januari 2027,
   Our Gallery, Wedding Gift (2 kartu BCA), dan form ucapan.

Catatan: video motion pembuka diambil dari assets.inviee.id (sama
dengan tema referensi) sehingga butuh koneksi internet saat dibuka.
----------------------------------------------------------------
