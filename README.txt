FIX REDZLAN-YANI — Perbaikan Komplit (Batch 2)
================================================

MASALAH YANG DIPERBAIKI DI BATCH INI:
  1. Halaman "kosong" setelah klik Buka Undangan
  2. Tombol pause/play musik hilang
  3. Our Gallery tidak muncul
  4. Foto Our Story tidak bisa diganti (masih demo Balinese)

ROOT CAUSE:
  Elementor frontend.min.js gagal load JS chunks (background-video,
  lightbox, gallery) karena config `urls.assets` memakai path RELATIF
  ("assets/hi.inviee.id/...") yang resolve ke /customer/redzlan-yani/assets/
  (404) bukan /tema-minang/assets/ (200).
  Akibatnya: 25 elemen tetap invisible, music widget tidak float, gallery
  tidak init, video motion tidak load.

  Tambahan: TypeError pada elbtnAmplop.onclick (element null) menghentikan
  eksekusi JS tertentu.

  Tambahan: 3 foto Our Story masih demo Balinese-*.webp (tidak ada mapping
  di theme-map.json, tidak ada input di admin panel).

============================================================
ISI PAKET
============================================================
  catalog.json                              → Data customer (fixed + storyPhoto)
  assets.bernaung.id/admin.js               → Admin JS (v18, +storyPhoto)
  assets.bernaung.id/admin.html             → Admin HTML (v18, +storyPhoto input)
  assets.bernaung.id/theme-map.json         → Path mapping (+storyPhoto, +resPlace, dll)
  assets.bernaung.id/edit-overrides.js      → (tidak diubah, referensi)
  tema-minang/index.html                    → Template (tidak diubah, referensi)
  customer/redzlan-yani/index.html          → HTML customer SIAP UPLOAD (fixed)

============================================================
PERBAIKAN DETAIL
============================================================

A. FIX HALAMAN KOSONG (Elementor chunk loading)
   - Ubah `urls.assets` dari relatif → absolut "/tema-minang/assets/..."
     (Elementor & Elementor Pro config)
   - Ubah `ajaxurl` dan `rest` → "#" (no-op, tidak ada WP backend)
   - Ubah `uploadUrl` → absolut "/tema-minang/assets/..."
   - Hasil: chunk background-video, lightbox, gallery sekarang load dari
     path yang benar → Elementor JS init dengan benar

B. FIX TYPEERROR elbtnAmplop
   - Inject script pembuat dummy elements (element-btnAmplop, element-amplop)
     sebelum base64 deferred script berjalan
   - Hasil: tidak ada lagi TypeError yang menghentikan JS

C. FIX MUSIC WIDGET (tombol pause/play hilang)
   - CSS fallback: force `.elementor-widget-wds_audio.elementor-fixed`
     ke position:fixed bottom:20px right:20px (50x50px)
   - Hasil: tombol musik muncul sebagai floating button di pojok kanan bawah
     bahkan jika Elementor JS gagal apply position:fixed

D. FIX INVISIBLE ELEMENTS (25 section tidak muncul)
   - JS fallback: setelah 5 detik, hapus class `elementor-invisible` dari
     semua elemen yang masih punya class itu
   - Hasil: semua section (Akad, Resepsi, Our Story, Gallery, RSVP, dst)
     menjadi terlihat bahkan jika Elementor JS gagal trigger animation

E. FIX OUR GALLERY TIDAK MUNCUL
   - CSS: `.e-gallery-item{opacity:1 !important; transform:none !important;}`
   - Root cause: gallery tidak init karena Elementor JS chunk loading gagal
     → setelah fix A, Elementor JS init dengan benar → gallery otomatis muncul
   - Fallback CSS memastikan gallery items terlihat bahkan jika JS gagal

F. FIX FOTO OUR STORY (tidak bisa diganti)
   - 3 foto demo Balinese-*.webp diganti dengan path customer:
     /customer/redzlan-yani/foto/story-1.jpg (Perkenalan)
     /customer/redzlan-yani/foto/story-2.jpg (Lamaran)
     /customer/redzlan-yani/foto/story-3.jpg (Pernikahan)
   - theme-map.json: tambah mapping storyPhoto1/2/3
   - admin.html: tambah 3 input "Foto Cerita (Our Story)" dengan file upload
   - admin.js: collectCustomerData tambah storyPhoto1/2/3
   - catalog.json: tambah storyPhoto1/2/3 defaults
   - User upload story-1/2/3.jpg ke customer/redzlan-yani/foto/ → foto berganti

G. FIX DUPLICATE SCRIPTS
   - Hapus duplikat `<script src="/tema-minang/data.js">` (404, path salah)
   - Hapus duplikat `<script src="/assets.bernaung.id/edit-overrides.js">`
   - Sisa hanya 3 script benar: data.js (relative), edit-overrides.js, rsvp.js

H. FIX SEBELUMNYA (masih ada):
   - Tanggal: "19 January 2027" → "19 Januari 2027"
   - Parents: hapus dobel "Putra dari", tambah gelar Bapak/Ibu
   - ResPlace: "Rumah Mempelai Wanita" → "Rumah Mempelai Pria"
   - Address: hapus sisa "Gunung Putri, Citeureup, Bogor"
   - Calendar: dates=20261231... → dates=20270119...
   - QR code widget: hidden (display:none)
   - WhatsApp form: hidden (display:none)
   - dividerImage: mapping + admin input + catalog field

============================================================
CARA UPLOAD
============================================================
OPSI A (cepat — langsung fix halaman live):
  1. Upload customer/redzlan-yani/index.html ke repo (overwrite)
  2. Upload catalog.json, assets.bernaung.id/admin.js, admin.html, theme-map.json
  3. Commit + Push
  4. Hard refresh https://bernaunginv.my.id/customer/redzlan-yani/ (Ctrl+Shift+R)

OPSI B (regenerate via admin panel):
  1. Upload SEMUA file ke repo
  2. Commit + Push
  3. Panel Admin → Daftar Customer → redzlan-yani → EDIT → BUAT UNDANGAN

UPLOAD FOTO STORY (setelah fix deploy):
  1. Upload story-1.jpg, story-2.jpg, story-3.jpg ke customer/redzlan-yani/foto/
  2. Bisa via Panel Admin (tab FOTO → "Foto Cerita") atau via GitHub Desktop
  3. Hard refresh halaman → foto Our Story berganti

VERIFIKASI:
  - Halaman tidak kosong setelah klik Buka Undangan ✓
  - Tombol musik muncul di pojok kanan bawah ✓
  - Gallery foto muncul (12 foto) ✓
  - Our Story foto bisa diganti (upload story-1/2/3.jpg) ✓
  - Tanggal "19 Januari 2027" ✓
  - Calendar link → 19 Jan 2027 ✓
  - QR code & WA form hilang ✓
