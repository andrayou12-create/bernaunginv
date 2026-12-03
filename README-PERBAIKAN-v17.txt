================================================================
BERNAUNG INVITATION - PERBAIKAN v17
(customer/redzlan-yani - tema-minang)
================================================================

FILE YANG DIUBAH (salin-timpa ke repository):
  1. customer/redzlan-yani/index.html   (halaman customer)
  2. tema-minang/index.html             (template - agar hasil Generate panel benar)
  3. tema-minang/assets/hi.inviee.id/wp-content/uploads/jet-form-builder/
     2130c1eb94bf7767173970321cca0a89/2025/02/Minang-8-design.webp
                                        (file BARU - fallback lokal latar cover)
  4. README-PERBAIKAN-v17.txt           (file ini)

----------------------------------------------------------------
PENYEBAB UTAMA "PC KOSONG SETENGAH" (ditemukan & dibuktikan
dengan render headless + pembandingan struktur dengan snapshot
tema referensi)
----------------------------------------------------------------
Section cover "Buka Undangan" (data-id 6f21f9) berada DI LUAR
wrapper <div class="elementor elementor-79781"> akibat sisa
ketidakseimbangan tag penutup warisan migrasi tema. Semua CSS
tema ber-scope ".elementor-79781 ..." (termasuk background di
post-79781.css) tidak pernah berlaku untuk section di luar
wrapper itu, sehingga:
  - sisi kiri tampilan PC putih kosong (kolom foto gate kolaps),
  - tinggi gate menyusut menjadi 216 px.

Selain itu blok CSS lama (v12) menimpa background slot DESAIN
dengan foto pasangan, sehingga latar resepsi/acara/ATM berbeda
dari tema referensi.

----------------------------------------------------------------
PERBAIKAN v17
----------------------------------------------------------------
1. POSISI GATE
   Blok <section 6f21f9> (cover "Buka Undangan": kolom foto kiri
   70% + kolom kanan) dipindah menjadi ANAK PERTAMA wrapper
   .elementor-79781 — sama seperti struktur tema referensi
   (fixed, menutup sisi kiri tampilan PC). Terverifikasi:
   gate full-screen 1600x900 di dalam root, sisi kiri terisi.

2. LATAR "BUKA UNDANGAN" & "NAMA TAMU" (permintaan:
   pertahankan 3 URL hi.inviee.id)
   - Cover sisi kiri  (2a2c9842):
       https://hi.inviee.id/wp-content/uploads/2025/07/
         minang-cover-buka-undangan-lzKzdZ.webp
   - Layar nama tamu  (446a84af):
       https://hi.inviee.id/wp-content/uploads/2025/07/
         minang-background-nama-VdFX9r.webp
   Keduanya ditulis sebagai CSS multi-layer:
     layer 1 = URL utama hi.inviee.id (dipertahankan),
     layer 2 = https://hi.inviee.id/wp-content/uploads/2025/07/
               fallback-minang-fix-lHWhZB.webp (fallback),
     layer 3 = file lokal tema (Minang-8.webp / Minang-8-design.webp).
   Bila layer atas gagal dimuat, layer di bawahnya otomatis
   digambar - latar tidak mungkin kosong.

3. RESEPSI, ACARA, ATM, PENUTUP = SAMA DENGAN REFERENSI
   Override foto pada slot desain DIHAPUS sehingga background
   kembali ke desain tema asli dari post-79781.css:
   - Save The Date (7a3cb75)  -> Minang-12
   - Strip We Found Love (36aa160) -> Minang-12
   - Kartu Akad/Resepsi (7e6dd3b/f98624e) -> Minang-8 (sudah benar)
   - Kartu amplop digital (c0b357f/5115e54) -> Minang-8
   - Gift Registry/Kirim Kado (431f80e/bb99adb) -> Minang-8
   - Section penutup (1312f71e) -> Minang-8
   Foto pasangan tetap pada slot FOTO: kartu cover (4fa2f33c),
   fallback video hero (e1cc96d), foto mempelai wanita/pria,
   dan Our Gallery (12 foto /customer/redzlan-yani/foto/).

4. TEMPLATE DISESGARAKAN
   tema-minang/index.html menerima blok CSS v17 yang sama
   (path relatif + fallback lokal Minang-8-design.webp yang tidak
   akan tertukar oleh penggantian foto panel admin), sehingga
   hasil "Generate" panel tidak mengulang masalah.

----------------------------------------------------------------
YANG SUDAH DIVERIFIKASI (render headless, PC 1600x900 & HP 390x844)
----------------------------------------------------------------
- Cover PC: kiri foto backdrop + "The Wedding of Yani & Redzlan
  15.01.2027", kanan kartu foto pasangan + Kepada Yth + tombol
  Buka Undangan. Tidak ada lagi area putih kosong.
- Setelah undangan dibuka: konten menggulir normal, backdrop kiri
  tetap tampil (fixed) - tidak kosong setengah.
- Save The Date + countdown hidup, Akad Nikah & Resepsi (Rabu,
  13 Januari 2027), Wedding Gift 2 kartu BCA
  (7112121237 Redzlan Malindo, 7112125160 Sri Handayani),
  Our Gallery 12 foto, RSVP & Wishes + daftar ucapan,
  section penutup, footer Bernaung.
- Musik tunggal /customer/redzlan-yani/music.mp3 (tanpa lagu
  tema jawa tersisa).
- Tampilan HP: cover penuh layar, konten utuh.
