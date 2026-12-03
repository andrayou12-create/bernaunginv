================================================================
BERNAUNG INVITATION - PERBAIKAN v16
(Panel Admin Edit Langsung/Generate + Tampilan HP)
================================================================

File yang diubah (salin-timpa ke repository):
  1. tema-minang/index.html                     (TEMPLATE tema — inti perbaikan)
  2. customer/redzlan-yani/index.html           (halaman customer)
  3. assets.bernaung.id/admin.js                (panel admin)
  4. assets.bernaung.id/theme-map.json          (pemetaan data → template)

----------------------------------------------------------------
PENYEBAB & PERBAIKAN
----------------------------------------------------------------

1. EDIT DI PANEL ADMIN MEMBUAT UNDANGAN EROK (RSVP hilang, galeri tidak muncul)
   Saat "Generate/Simpan" panel admin membangun ulang halaman customer dari
   TEMPLATE tema-minang/index.html — semua perbaikan sebelumnya tertimpa
   karena bug masih ada di template. Sekarang SEMUA perbaikan dipindahkan
   ke template, jadi halaman hasil generate langsung benar:
   - Audio kedua (lagu tema jawa "Kasetyan Jati.mpeg") dihapus dari template
     → musik tidak pernah double lagi; hanya /customer/<slug>/music.mp3
   - Script show-hide amplop dinetralkan → Wedding Gift tampil (tidak kolaps)
   - Blok CSS slot foto pasangan memakai path demo yang otomatis diganti
     panel admin (fotoCover → cover.jpg, fotoCouple → berdua.jpg)
   - Slideshow, video motion, animasi lottie → URL benar/absolut
   - 117 sticker ucapan + script kompresi foto → path lokal benar
   - Lightbox galeri: hash lama dibuang → klik foto galeri membuka
     foto customer (bukan foto demo)
   - Blok integrasi Bernaung yang tadinya dobel → disisakan satu
     (data.js + edit-overrides.js + rsvp.js satu set)

2. RSVP HILANG DI PRATINJAU PANEL
   - Pratinjau live (buildPreviewHTML) sekarang menyuntikkan data.js inline
     + edit-overrides.js sehingga form RSVP dan ucapan tampil di pratinjau
   - Simpan ke GitHub tidak lagi menginjeksi tag ganda (guard ditambahkan)

3. INISIAL Y | R BERJAUHAN (tampilan HP & panel)
   - Kolom inisial dibuat rapat di tengah (Y | R bersambung) di semua
     ukuran layar, sesuai tema referensi. Diuji: jarak Y→R = 0px.

4. PANEL ADMIN: PEMETAAN INSTAGRAM DIPERBAIKI
   - Find "mempelai" terlalu umum (menulari teks lain, mis.
     "Rumah Mempelai Wanita"). Diganti find presisi per slot:
     @mempelai-wanita / @mempelai-pria + URL Instagram.

----------------------------------------------------------------
CATATAN
----------------------------------------------------------------
- Section opsional (Live Streaming, Dress Code, Ngunduh Mantu, Kirim Kado,
  Gift Registry) otomatis disembunyikan oleh panel bila datanya kosong.
- Video motion pembuka tetap dari assets.inviee.id (sama dengan referensi).
- Semua sudah diuji: simulasi generate dari template + render browser
  (cover, monogram, musik, amplop 2 kartu BCA, galeri, RSVP + daftar ucapan).
================================================================
