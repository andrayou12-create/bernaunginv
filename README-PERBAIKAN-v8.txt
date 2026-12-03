================================================================
BERNAUNG INVITATION — PERBAIKAN v8 (redzlan-yani + tema-minang)
================================================================
Versi ini memperbaiki AKAR MASALAH, bukan tambal-sulam. Semua
sudah diuji di browser (PC 1366px & HP 390px) sebelum dikirim.

AKAR MASALAH YANG DITEMUKAN
===========================
1. STRUKTUR HTML PECAH (penyebab terbesar)
   <div class="elementor elementor-79781"> (wrapper utama tema) menutup
   terlalu awal karena ada </div> liar setelah </section>. Akibatnya 4
   elemen terakhir keluar dari wrapper:
   - section 6f21f9  = BACKDROP FOTO KIRI layar PC (fixed 70% kiri)
   - container a96fb20 = tombol MUSIK pause/play (widget wds_audio)
   - widget 96fe884, 105d861d
   Semua CSS tema di-scope ke ".elementor-79781", jadi elemen di luar
   wrapper TIDAK dapat style sama sekali -> kiri PC putih kosong,
   tombol musik hilang, footer kacau.
   Fix: </div> liar dihapus, wrapper kini menutup SETELAH section
   6f21f9 (persis seperti HTML referensi minang-elegance).

2. CSS lama (v6/v7) menyembunyikan tombol musik asli
   (.elementor-widget-wds_audio display:none) + script penggantinya
   rusak (tag <script> bersarang tanpa penutup -> SyntaxError yang
   mematikan script lain). Fix: dihapus semua; tombol musik ASLI tema
   (kanan bawah, ikon nada) sekarang muncul dan berfungsi play/pause.
   Tidak ada lagi dua lagu / dua tombol.

3. 5 gambar desain tema masih menunjuk hi.inviee.id (sekarang 403):
   Opening-Minang-Final-Fix, minang-background-nama,
   minang-cover-buka-undangan, fallback-minang-fix, Background-atm1.
   Fix: post-79781.css diarahkan ke file lokal, lalu halaman customer
   menimpa slot-slotnya dengan FOTO CUSTOMER:
   - Kartu cover + layar "Buka Undangan" -> foto/cover.jpg
   - Backdrop kiri PC + kolom kanan backdrop -> foto/berdua.jpg
   - Strip "We Found Love" (36aa160)      -> foto/berdua.jpg
   - Background bagian nama               -> foto/berdua.jpg
   - Slideshow Save The Date              -> galeri-1.jpg + galeri-2.jpg

4. RSVP & ucapan tidak muncul: data.js sebelumnya "hide": true ->
   rsvp.js menyembunyikan seluruh form. Fix: hide=false, mode sheet
   dengan appscript dari katalog. Form Bernaung (Nama, Hadir/Tidak,
   Ucapan & Doa, KIRIM UCAPAN) kini tampil di bagian
   "RSVP & Wishes" (PC & HP sudah dites).

5. GALERI disembunyikan oleh overrides.json lama (section 7bc476a8
   "Our Gallery" display:none). Fix: hanya galeri yang di-unhide;
   section demo lain (Live Streaming, Gift Registry, Dress Code,
   Amplop digital, Ngunduh Mantu) tetap disembunyikan karena datanya
   kosong/milik demo.

6. TANGGAL salah di beberapa titik (sisa data lama "13 Januari /
   Rabu"): akad & resepsi sekarang "Selasa, 19 Januari 2027",
   countdown (40 hari -> target 19 Jan), dan link Google Calendar
   (20270119). Judul lagu pada widget musik = nama lagu asli.

7. FOOTER BERNAUNG kacau: template footer (370686) terbenam di dalam
   kolom kanan (lebar 200px) dan tertutup backdrop (z-index 99).
   Fix: footer dipindah ke body level (lebar penuh), CSS footer
   post-370686.css ikut dimuat, diberi latar maroon #5D0505 + z-index
   di atas backdrop, ikon & teks krem. Footer hitam "Bernaung
   Invitation © 2026" ditambahkan di paling bawah — sekarang selaras
   dengan tema lain (nasirin-mila dkk).

8. FILE BARU: chunk JavaScript Elementor (background-video,
   lightbox, background-slideshow, section-stretched-section, video)
   diunduh dari SVN resmi wordpress.org dan disimpan di
   tema-minang/assets/hi.inviee.id/.../elementor/assets/js/chunks/
   -> galeri & fitur frontend tidak lagi error. Sisa error console
   (autoplay) diredam; console kini BERSIH.

9. PANEL ADMIN (admin.html + admin.js): input foto baru ditambahkan
   — "Foto Slideshow Save The Date 1 & 2", "Background We Found
   Love", "Foto Section Penutup" — supaya order tema minang
   berikutnya bisa mengisi slot tersebut.

10. tema-minang/index.html (template induk) juga diperbaiki
    (struktur wrapper + footer) supaya regenerasi order berikutnya
    tidak mengulang masalah yang sama.

CARA UPLOAD (pilih salah satu)
==============================
OPSI A — cepat (perbaikan customer saja):
  1. customer/redzlan-yani/index.html
  2. customer/redzlan-yani/data.js
  3. customer/redzlan-yani/overrides.json
  -> commit & push. Selesai.

OPSI B — lengkap (disarankan, termasuk asset tema & panel admin):
  Upload SEMUA file/folder di dalam paket ini ke root repository,
  timpa file lama:
  - admin.html
  - assets.bernaung.id/admin.js
  - customer/redzlan-yani/  (index.html, data.js, overrides.json)
  - tema-minang/index.html
  - tema-minang/assets/hi.inviee.id/wp-content/uploads/elementor/css/post-79781.css
  - tema-minang/assets/hi.inviee.id/wp-content/plugins/elementor/assets/js/chunks/  (5 file baru)
  -> commit & push.

YANG PERLU DILAKUKAN ANDA SETELAHNYA
====================================
- Hard-refresh (Ctrl+Shift+R) bila browser masih memuat versi lama.
- Form RSVP aktif memakai Apps Script /dev (butuh login pemilik).
  Bila sudah deploy /exec, ganti URL di data.js (bagian "rsvp") atau
  lewat Panel Admin agar ucapan tamu tampil di daftar.
- Foto slot (slideshow, background, penutup) bisa diganti kapan saja
  lewat Panel Admin -> tab customer -> FOTO UNDANGAN.

VERIFIKASI YANG SUDAH DILAKUKAN (browser sungguhan)
===================================================
[PC 1366x768]
- Cover: kartu foto customer di kanan + backdrop foto & nama di kiri
- Klik "Buka Undangan": scroll terbuka, musik tombol kanan-bawah
  muncul, toggle play/pause berfungsi
- Backdrop kiri tetap diam saat konten bergulir (seperti referensi)
- We Found Love, mempelai, Save The Date, akad/resepsi (Selasa,
  19 Januari 2027), lokasi, galeri 12 foto, RSVP & Wishes, penutup
- Footer maroon "Bernaung Invitation" + footer hitam © 2026
- Console: BERSIH (0 error)
[HP 390x844]
- Layar penuh tanpa backdrop, form RSVP rapi, tombol musik ada
