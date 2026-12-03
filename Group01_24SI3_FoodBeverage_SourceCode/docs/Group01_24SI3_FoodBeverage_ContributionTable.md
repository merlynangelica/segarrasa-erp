# Contribution Table — SegarRasa ERP

**Group 01 · 24SI3 · Food & Beverage**

Kolom sesuai Paket Penyerahan: nama, role, module, fitur F yang dibangun, T yang diuji, dan key commits. Kolom F dan T mengikuti pembagian kerja kelompok. **Key commits** merangkum fokus commit tiap anggota, termasuk dokumen MD yang disusun dan diperbarui bersama oleh keempat anggota di repository GitHub. Screenshot bukti T-01–T-36 dibagi ke empat anggota sesuai kolom Tester di Test Results; hash lengkapnya dapat dilihat di commit history repository (perintah di bawah).

| Nama | NIM | Role | Module | Fitur F yang dibangun | T yang diuji | Key commits | Kontribusi (%) |
|---|---|---|---|---|---|---|---|
| Katherine Yap | 03081240047 | Product Owner / Project Manager | Sales, CRM | F-01 App switcher dan otorisasi · F-02 Contacts dan credit exposure · F-04 CRM Lead/Opportunity · F-05 Quotation → SO · F-06 Diskon dan kunci harga · F-10 Validasi batas kredit | T-01–T-04, T-07–T-12 | Riwayat alur dan flow proses bisnis (Order-to-Cash, Procure-to-Pay), validasi SR dan Decision Log · ikut menyusun dan memperbarui seluruh dokumen MD · screenshot bukti T-01–T-04, T-07–T-10 | 25 |
| Valentino Riffan | 03081240033 | Lead AI Developer | Purchase, Inventory | F-03 Produk dan variant SKU · F-07 Reservasi dan Available · F-08 Partial delivery/backorder · F-11 RFQ dan PO · F-12 Receipt accepted qty · F-17 Internal Transfer · F-22 Approval PO | T-05–T-06, T-11–T-14, T-17–T-20, T-29–T-30 | Backend (API, database, aturan bisnis SR) dan AI integration · ikut menyusun dan memperbarui seluruh dokumen MD · screenshot bukti T-05–T-06, T-11–T-14, T-17–T-20, T-29–T-30 | 25 |
| Merlyn Angelica | 03081240036 | UI/UX dan Frontend Lead | Quality, Sales (co-owner) | F-13 Quality Check · F-19 Dashboard yang dapat ditelusuri · kontribusi F-05 · layar S-01–S-18 | T-21–T-22, T-33–T-34 | UI/UX: desain layar S-01–S-18, pola tampilan, dan dashboard · ikut menyusun dan memperbarui seluruh dokumen MD · screenshot bukti T-21–T-22, T-33–T-34 | 25 |
| Edward Narto | 03081240028 | QA dan Deployment Lead | Accounting/Invoicing, Quality (co-owner) | F-09 Invoice berdasarkan delivery · F-14 Vendor Bill three-way match · F-15 Ledger dan COGS · F-16 Pembayaran parsial · F-18 Return dan Credit Note · F-20 Audit trail · F-21 Tax dan rounding · deployment publik | T-15–T-16, T-23–T-28, T-31–T-32, T-35–T-36 | Accounting dan Trial Balance (jurnal, invoice, bill, payment), deployment, backup frontend bila ada masalah · ikut menyusun dan memperbarui seluruh dokumen MD · screenshot bukti T-15–T-16, T-23–T-28, T-31–T-32, T-35–T-36 | 25 |

Fitur opsional F-23 (Lot dan monitoring expiry) juga diimplementasikan oleh Valentino Riffan (modul Inventory), diuji lewat `test_lot_expiry_fefo`.

## Mengambil key commits dari repository

```bash
# daftar commit per anggota
git shortlog -sn --all
# commit seorang anggota (ganti nama sesuai akun Git)
git log --author="Nama Anggota" --oneline
```

Perintah di atas dapat dipakai dosen atau anggota untuk menelusuri hash commit yang mendukung ringkasan di kolom **Key commits**.
