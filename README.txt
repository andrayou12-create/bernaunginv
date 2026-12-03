FIX REDZLAN-YANI — 4 Perbaikan Komplit
=========================================

ISI PAKET:
  catalog.json                              → Data customer redzlan-yani (fixed)
  assets.bernaung.id/admin.js               → Admin panel JS (fixed, v18)
  assets.bernaung.id/admin.html             → Admin panel HTML (fixed, v18)
  assets.bernaung.id/theme-map.json         → Path mapping tema-minang (fixed)
  tema-minang/index.html                    → Template tema-minang (tidak diubah, referensi)
  customer/redzlan-yani/index.html          → HTML customer SIAP UPLOAD (fixed langsung)

============================================================
PERBAIKAN YANG DILAKUKAN
============================================================

1. PERBAIKAN KATA DOUBLE & TYPO
   - "Putra dari Buskamil dan Nenni Roharti" → "Bapak Buskamil & Ibu Nenni Roharti"
     (template sudah punya label "Putra Kedua dari" — jadi sebelumnya dobel "Putra dari")
   - "Putri dari Suwignyo dan Rofiah" → "Bapak Suwignyo & Ibu Rofiah"
   - Gelar "Bapak"/"Ibu" ditambahkan ke nama ayah/ibu kedua mempelai
   - Resepsi place: "Rumah Mempelai Wanita" → "Rumah Mempelai Pria"
     (sebelumnya Akad & Resepsi sama-sama "Rumah Mempelai Wanita" — sekarang dibedakan)
   - Admin.js: auto-composition "Putra dari..." dihapus, validation dilonggarkan
     (sebelumnya WAJIB diawali "Putra dari"/"Putri dari")

2. PERBAIKAN MAPPING DATA & KALENDER
   - Tanggal: "Selasa,19 January 2027" → "Selasa, 19 Januari 2027" (4 field)
   - parseDateID: tambah nama bulan Inggris (january, february, march, july,
     september, november) supaya tombol "Add to Calendar" mengarah ke 19 Jan 2027
     (sebelumnya tetap 31 Des 2026 karena parseDateID gagal parse "January")
   - Calendar link: "dates=20261231T010000Z/20261231T090000Z"
     → "dates=20270119T010000Z/20270120T010000Z"
   - theme-map.json: tambah field resPlace, akadAddress, resAddress, dividerImage
     (sebelumnya tema-minang tidak punya mapping untuk field-field ini)
   - Address: hapus sisa "Gunung Putri, Citeureup, Bogor" dan "Jawa Barat"
     yang tertinggal di bawah alamat customer (bug substitution multi-line <br/>)

3. PENGHAPUSAN QR TAMU & FORM WHATSAPP
   - QR Code widget (ewf-barcode) disembunyikan via CSS display:none
   - Form WhatsApp (wdp-wa-form "Confirm via WhatsApp") disembunyikan via CSS
   - Hanya menyisakan: info alamat kado + tombol Copy alamat/rekening
   - theme-map.json: tambah hide rule ewfBarcode + waForm (untuk regenerasi masa depan)

4. PERBAIKAN FOTO DI BAWAH SURAT AR-RUM
   - theme-map.json: tambah field "dividerImage" yang memetakan ke
     gambar statis bunga-minang-Pc6Gt1.webp
   - admin.js: collectCustomerData() tambah field dividerImage
   - admin.html: tambah input "Foto Pembatas / Dekor (di bawah QS. Ar-Rum)"
     dengan id="c_dividerImage" + file upload
   - catalog.json: tambah dividerImage: "/customer/redzlan-yani/foto/divider.jpg"
   - Catatan: HTML customer saat ini masih pakai bunga-minang default
     (customer belum upload divider.jpg). Setelah upload foto divider ke
     customer/redzlan-yani/foto/divider.jpg, regenerate untuk menggantikan.

============================================================
CARA UPLOAD
============================================================

OPSI A — UPLOAD LANGSUNG HTML CUSTOMER (paling cepat):
  1. Upload customer/redzlan-yani/index.html ke repo (overwrite)
     → langsung fix halaman live tanpa regenerate
  2. Upload catalog.json ke root repo (overwrite)
  3. Upload assets.bernaung.id/admin.js, admin.html, theme-map.json
     (overwrite yang lama)
  4. Commit + Push via GitHub Desktop
  5. Hard refresh https://bernaunginv.my.id/customer/redzlan-yani/ (Ctrl+Shift+R)

OPSI B — REGENERATE VIA ADMIN PANEL (lebih "resmi"):
  1. Upload SEMUA file di paket ini ke repo (overwrite yang lama)
  2. Commit + Push via GitHub Desktop
  3. Buka Panel Admin → Daftar Customer → redzlan-yani → EDIT
  4. Klik "BUAT UNDANGAN" untuk regenerate HTML customer
  5. HTML baru akan punya semua fix (tanggal, parents, place, address,
     QR/WA hidden, dividerImage mapping)

VERIFIKASI (cek di halaman live setelah upload):
  - Tanggal: "19 Januari 2027" (bukan "19 January 2027")
  - Parents: "Bapak Buskamil & Ibu Nenni Roharti" (tanpa dobel "Putra dari")
  - Akad: "Rumah Mempelai Wanita", Resepsi: "Rumah Mempelai Pria"
  - Alamat: hanya "Dusun Tempel Sari..." (tanpa "Gunung Putri, Citeureup, Bogor")
  - Tombol "Add to Calendar": mengarah ke 19 Januari 2027 (bukan 31 Des 2026)
  - QR Code widget: HILANG (tidak muncul di pojok kanan)
  - Form "Confirm via WhatsApp" di bagian Wedding Gift: HILANG
  - Foto pembatas bunga di bawah QS. Ar-Rum: bisa diganti via Panel Admin
    (tab ACARA → "Foto Pembatas / Dekor")

============================================================
CATATAN TEKNIS
============================================================
- admin.js version bump: v=16 → v=18 (wajib untuk bypass cache browser)
- tema-minang/index.html TIDAK diubah (masih template demo Yunita & Riyan)
  — semua substitution terjadi saat admin.js generate HTML customer
- div balance customer HTML: -10 (pre-existing di source, tidak diperbaiki
  karena bersifat kosmetik dan tidak mengganggu rendering browser)
- edit-overrides.js tidak diubah (tidak terkait issue ini)
