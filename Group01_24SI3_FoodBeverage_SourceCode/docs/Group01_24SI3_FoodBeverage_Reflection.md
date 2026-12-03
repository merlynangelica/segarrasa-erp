# Pertanyaan Refleksi — SegarRasa ERP

**Group 01 · 24SI3 · Food & Beverage** · Disusun bersama oleh M1 Katherine Yap, M2 Valentino Riffan, M3 Merlyn Angelica, M4 Edward Narto

Jawaban atas dua pertanyaan refleksi pada bagian 12 handout. Setiap klaim merujuk SR, F, S, T, atau angka dataset; rinciannya ada di [Decision Log](Group01_24SI3_FoodBeverage_DecisionLog.md) dan [Test Results](Group01_24SI3_FoodBeverage_TestResults.md).

## Reflection 1 — Konflik stakeholder yang paling sulit

**Konflik yang kami anggap paling sulit adalah SR-05 vs SR-06 (D-03): tagihan vendor atas barang yang ditolak Quality.** Nina (Procurement) ingin Vendor Bill PO00003 dibuat untuk seluruh 12 botol BVG-500-LEM agar pembayaran ke vendor V01 cepat dan hubungan dengan pemasok tetap baik. Sari (Finance) menolak membayar 2 botol yang gagal di Quality. Konflik ini sulit karena menyentuh tiga modul sekaligus (Purchase, Quality, Accounting) dan setiap pilihan langsung mengubah angka stok, AP, dan ledger.

**Keputusan.** Kami memilih opsi B: Vendor Bill dibuat dari Receipt dan billed qty dibatasi accepted qty hasil QC (three-way match PO–Receipt–Bill, F-14, F-12, F-13, layar S-10–S-12). Bila vendor mengklaim lebih dari accepted, bill berstatus **Mismatch** dan posting diblokir sampai Finance memilih "Resolve: tagih sebatas accepted".

**Angka dataset.** PO00003: dipesan 12 × Rp15.000 = Rp180.000 (+ PPN Rp19.800 = Rp199.800). QC00001: 10 Pass, 2 Fail. Bill yang diposting hanya 10 × Rp15.000 = Rp150.000 + PPN Rp16.500 = **Rp166.500**, sehingga AP naik dari Rp220.000 menjadi **Rp386.500** (T-23). Stok BVG-500-LEM di WH-PKU naik dari 30 ke 40, bukan 42, dan nilai persediaan bertambah Rp150.000. Nilai barang ditolak Rp30.000 (Rp33.300 dengan PPN) tidak masuk stok maupun AP. Bill yang mengklaim 12 unit berstatus Mismatch dan AP tetap Rp220.000 (T-24).

**Nilai bisnis yang dikorbankan.** Kecepatan pembayaran ke vendor dan kenyamanan Procurement. Pembayaran V01 tertunda sampai selisih diselesaikan, dan ada risiko hubungan dengan pemasok memburuk bila Mismatch sering terjadi.

**Alternatif yang ditolak.** Opsi A (bill sesuai ordered qty 12 unit) ditolak karena perusahaan akan mengakui utang Rp199.800 untuk barang senilai Rp166.500 yang benar-benar diterima. Selisih Rp33.300 menjadi pembayaran atas barang rusak, dan ledger persediaan tidak lagi cocok dengan stok fisik. Kami juga menolak varian "posting dulu, koreksi belakangan" karena koreksi manual adalah sumber mismatch stok–bill–ledger yang ingin dicegah handout.

**Mitigasi.** Selisih 2 unit tercatat otomatis di QC record dan bill Mismatch sebagai dasar klaim atau retur ke vendor. Tombol Resolve memungkinkan Finance segera memposting bagian yang sah (Rp166.500) tanpa menunggu negosiasi selesai. Antrean QC terlihat di dashboard Quality agar inspeksi tidak menjadi bottleneck (D-06), dan Procurement tidak bisa mengubah accepted qty setelah QC memutuskan (T-22).

**Konflik lain yang juga berat** adalah SR-03 vs SR-04 (D-02): permintaan 45 botol BVG-250-LEM saat Available hanya 40 (On Hand 50 − Reserved 10 untuk S00004). Kami memblokir pesanan di atas Available (T-12) dan menyediakan partial delivery + backorder (T-13), transfer dari OUT-MRP (T-29), atau RFQ baru sebagai jalan keluar. Yang dikorbankan adalah penjualan instan 5 botol.

## Reflection 2 — Bagian yang tampak benar secara visual tetapi logikanya salah

**Contoh utama: DF-01, Credit Note pada alur retur (F-18, S-16).** Layar retur tampil lengkap: empat tahap Sales → Quality → Warehouse → Finance, tombol Credit Note tersedia, dan tidak ada pesan error di tampilan. Masalahnya ada di logika: validasi credit note merujuk kolom database yang tidak ada. Akibatnya, setelah Warehouse memproses retur, stok sudah kembali tetapi Credit Note gagal dibuat, sehingga AR, PPN keluaran, dan pembalikan COGS tidak terkoreksi. Ini persis jenis mismatch stok–invoice–ledger yang dilarang SR-13.

**Cara terdeteksi.** Uji otomatis T-31 (retur 2 dari 6 Lemon) gagal saat dijalankan ulang setelah perubahan modul retur. Test mengharapkan credit net Rp30.000 + PPN Rp3.300 = Rp33.300, COGS reversal Rp18.000, stok WH kembali menjadi 46, dan AR turun menjadi Rp1.116.600. Pemeriksaan visual saja tidak akan menemukan ini, karena layar tetap terlihat normal.

**Cara diperbaiki.** Validasi diubah agar memakai kolom yang benar (`validated_at` dan `credit_net`). Pembuatan Credit Note dan jurnalnya dijalankan dalam satu transaksi dengan update bersyarat status, sehingga klik ulang tidak membuat Credit Note kedua (SR-15).

**Cara diuji ulang.** Seluruh 53 uji otomatis dijalankan ulang dan PASS, termasuk T-31, T-31b (urutan tahap retur dan peran), dan T-32 (retur 7 unit ditolak karena maksimal 6; Credit Note tidak terbentuk dua kali). Hasilnya juga dicek di UI aplikasi publik dari kondisi baseline: RINV/2026/0001 Rp33.300, COGS reversal Rp18.000, WH 46 (bukti `bukti/T-31*.png`). Trial Balance tetap seimbang (`test_trial_balance_always_balanced`).

**Contoh lain yang kami temukan:**

- **DF-07 — kartu Profit per Departemen berlabel "IMPAS".** Kartunya rapi, tetapi Warehouse dan Finance selalu Rp0 karena akun biaya 6200/6300 tidak pernah diposting. Ditemukan saat menelusuri rumus KPI ke jurnal (F-19, SR-19). Dicatat sebagai keterbatasan terbuka di Decision Log karena pencatatan biaya operasional tidak termasuk F-01–F-23.
- **DF-05 — tombol "New Variant SKU" tidak muncul untuk Procurement.** Halaman produk tampil normal, tetapi tombol memeriksa nama izin yang salah, sehingga UI tidak sesuai dengan aturan akses (SR-16, F-03). Ditemukan lewat uji per role, diperbaiki, lalu diuji lewat `test_procurement_creates_product`.
- **DF-08 — quotation di atas credit limit tersimpan tanpa peringatan.** Aturan SR-09 tetap ditegakkan saat Confirm (T-04 menolak dengan 409), tetapi user baru tahu setelah menekan tombol. Dicatat sebagai perbaikan UX.

**Pelajaran.** Output AI paling meyakinkan justru pada bagian yang paling berisiko: layar yang lengkap dan rapi membuat kesalahan logika tidak terlihat. Karena itu kami menetapkan expected value dari angka handout, bukan dari output aplikasi, lalu menjalankan ulang semua test setelah setiap perubahan dan mencocokkan jurnal di Trial Balance.
