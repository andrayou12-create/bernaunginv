============================================================
 BERNAUNG INVITATION — PERBAIKAN v20
 Customer: redzlan-yani (Yani & Redzlan)
 Tema: Minang Elegance (temuwaktu reference)
============================================================

>>> RINGKASAN MASALAH YANG DIPERBAIKI <<<

  Sumber masalah di repo GitHub saat ini:
    File: tema-minang/assets/hi.inviee.id/wp-content/uploads/
          elementor/css/post-79781.css
    Versi yang ADA di repo/main saat ini MASIH menggunakan
    foto demo couple (Minang-8.webp dan Minang-12.webp) sebagai
    background-image dari 18 section. Foto demo couple tsb
    adalah foto pasangan Minangkabau berpakaian adat — BUKAN
    desain tema — sehingga halaman customer terlihat seperti
    "tema hilang" / "background mempelai" yang Anda lihat.

  Akibatnya di halaman live bernaunginv.my.id/customer/redzlan-yani:
    - Cover sebelum "BUKA UNDANGAN" tertutup foto demo couple
    - Section "Save The Date", "We Found Love", Akad, Resepsi
      tertutup foto demo couple
    - Section Gift Registry / rekening / Kirim Kado tertutup
      foto demo couple (seharusnya POLOS / Background-atm1)
    - Section fallback video hero tertutup foto demo couple

  Yang Anda sebut sebagai "minang-8design.webp" = Minang-8.webp
  (demo couple photo) yang dipakai sebagai background.


>>> JAWABAN PERTANYAAN ANDA <<<

  Q1: "di asset bernaung sudah ada semua filenya,
       kenapa harus buat folder assets lagi di tema minang?"

  A1:  Folder /tema-minang/assets/ TIDAK dibuat baru — folder
       ini sudah ADA di repo (berisi: bunga-minang-Pc6Gt1.webp
       di 2025/07, chip-atm1.webp di 2024/12, dll).

       v20 hanya MENAMBAH 5 file gambar baru ke folder yang
       sudah ada, karena 5 file gambar desain tema asli tsb
       BELUM ada di repo manapun (tidak ada di /tema-minang/
       assets/, tidak ada di /assets.bernaung.id/).

       5 file tsb adalah background desain asli tema Minang
       Elegance (sama persis dengan referensi temuwaktu):
         - minang-cover-buka-undangan-lzKzdZ.webp  (cover)
         - minang-background-nama-VdFX9r.webp       (Nama Tamu)
         - Opening-Minang-Final-Fix.webp           (opening)
         - Background-atm1.webp  (polos, ATM/gift)  (ATM bg)
         - fallback-minang-fix-lHWhZB.webp          (fallback)

       Ke-5 file sudah diverifikasi via VLM — SEMUA adalah
       desain background bertekstur (floral, tradisional
       Minangkabau, polos) — TIDAK ADA foto manusia.

       File chip-atm1.webp yang sudah ada di repo TIDAK dapat
       dipakai sebagai pengganti Background-atm1.webp karena
       chip-atm1.webp adalah ikon kecil 150x150 px (chip
       kartu SIM/ATM) untuk dekorasi — BUKAN background section.


  Q2: "kenapa background masih menggunakan foto minang-8design.webp?"

  A2:  Karena perbaikan v19 SEBELUMNYA belum pernah ditarik ke
       repo GitHub. File post-79781.css di repo/main masih
       versi lama yang mereferensikan Minang-8.webp dan
       Minang-12.webp (foto demo couple).

       v20 menggantinya dengan CSS tema asli yang mereferensikan
       5 desain background yang benar (jumlah referensi: 18,
       sama dengan jumlah section yang sebelumnya rusak).


  Q3: "kan sudah dibilang untuk background pakai referensi
       dari tema temuwaktu. coba selaraskan lagi dengan assetnya"

  A3:  v20 SUDAH selaras dengan referensi temuwaktu:
       - 6 kemunculan bunga-minang-Pc6Gt1.webp (dekorasi sisi
         pada 3 section: 852860c "We Found Love", 6101e752
         "Our Story", 2bd06f71) — SAMA PERSIS dengan referensi
         temuwaktu (jumlah dan lokasi identik).
       - Background section pakai 5 desain asli tema (bukan
         foto demo couple).
       - Section 36aa160 ("We Are Getting Married") sekarang
         POLOS (background image dihapus) — sesuai aslinya.


>>> ISI ZIP v20 <<<

  A. File yang DIPERBARUI (timpa yang ada di repo):

     1. customer/redzlan-yani/index.html
        - Hapus 4 aturan CSS "foto override" yang sebelumnya
          menutup desain tema dengan foto pasangan
          (elementor 4fa2f33c, 2a2c9842, 446a84af, e1cc96d)
        - Hapus blok <style id="bng-design-restore">
        - Kosongkan rule background section 36aa160 (jadi polos)
        - Boost ?ver= pada link post-79781.css agar browser
          tidak pakai cache CSS lama

     2. tema-minang/index.html
        - Perubahan sama dengan customer index (di template
          tema agar customer baru ke depan langsung benar)

     3. tema-minang/assets/hi.inviee.id/wp-content/uploads/
        elementor/css/post-79781.css
        - Ganti SELURUH isi dengan CSS tema asli dari hi.inviee.id
        - Semua URL background kini menunjuk ke path LOKAL di
          /tema-minang/assets/hi.inviee.id/wp-content/uploads/...
          (tidak ada lagi referensi ke Minang-8/12.webp)


  B. File BARU yang DITAMBAHKAN ke repo (tidak ada sebelumnya):

     4. tema-minang/assets/hi.inviee.id/wp-content/uploads/
        2025/07/minang-cover-buka-undangan-lzKzdZ.webp  (296 KB)
        Background cover "Buka Undangan" — ornate florals +
        bangunan Minangkabau (cream + maroon)

     5. tema-minang/assets/hi.inviee.id/wp-content/uploads/
        2025/07/minang-background-nama-VdFX9r.webp  (613 KB)
        Background section "Nama Tamu" / cover kiri /
        "We Found Love" — rumah adat + palem + bunga + gunung

     6. tema-minang/assets/hi.inviee.id/wp-content/uploads/
        2025/07/fallback-minang-fix-lHWhZB.webp  (370 KB)
        Background fallback section video hero — ornamen
        vintage (kupu-kupu, bunga, palem, rumah Minangkabau,
        gunung) dalam nuansa sepia + burgundy

     7. tema-minang/assets/hi.inviee.id/wp-content/uploads/
        2024/12/Background-atm1.webp  (4 KB)
        Background polos untuk Gift Registry, rekening,
        Kirim Kado — tekstur abstrak abu-abu muda (tanpa orang)

     8. tema-minang/assets/hi.inviee.id/wp-content/uploads/
        2025/09/Opening-Minang-Final-Fix.webp  (630 KB)
        Background opening / Save The Date — foliage tropis,
        bunga, frame tradisional, motif batik


>>> CARA DEPLOY <<<

  1. Unzip file ini di root repo lokal bernaunginv.
  2. File A1/A2/A3 akan menimpa file lama (post-79781.css
     terutama — pastikan commit).
  3. File B4..B8 adalah file baru — git add, lalu commit.
  4. git push origin main
  5. Vercel akan auto-deploy. Tunggu ± 1 menit.
  6. Buka https://bernaunginv.my.id/customer/redzlan-yani
     Lakakan hard refresh (Ctrl+Shift+R / Cmd+Shift+R) untuk
     memastikan CSS baru termuat (cache browser lama mungkin
     masih menyimpan post-79781.css versi lama).


>>> VERIFIKASI SETELAH DEPLOY <<<

  - Buka halaman customer/redzlan-yani
  - Cover awal (sebelum klik "BUKA UNDANGAN") sekarang
    menampilkan desain background Minang (ornate florals +
    bangunan adat), BUKAN foto mempelai demo
  - Section "Save The Date", "We Found Love", Akad, Resepsi
    menampilkan desain background tema (tanpa foto orang)
  - Section Gift Registry / rekening / Kirim Kado polos
    (tekstur abu-abu muda)
  - Section "Our Story" tetap menampilkan foto pasangan
    customer (di slot foto, bukan di background)
  - 6 dekorasi bunga-minang-Pc6Gt1.webp tetap di 3 section
    yang sama persis seperti referensi temuwaktu

  Jika masih melihat foto demo couple, kemungkinan browser
  cache — lakukan hard refresh atau buka di tab incognito.


>>> TOTAL UKURAN ZIP <<<

  +/- 2 MB (5 file webp baru + 2 file HTML + 1 file CSS)

============================================================
