# KEMBARA Supply — Apparel Template

Template toko apparel urban outdoor berbahasa Indonesia dalam satu file `index.html`: tampilan editorial dengan sistem toko lengkap sisi pembeli dan penjual. Dibangun sebagai karya portofolio.

**Live demo:** https://yanuarmdhn.github.io/kembara-apparel-template/

Akun demo (tombol **Isi akun demo** di halaman login):
- Pembeli: `pembeli@kembara.id` / `kembara123`
- Penjual: `seller@kembara.id` / `kembara123`

## Preview

### Desktop
![Preview desktop](screenshots/preview-desktop.png)

### Mobile — Year End Sale
![Preview mobile](screenshots/preview-mobile.png)

### Katalog Mobile
![Katalog mobile](screenshots/catalog-mobile.png)

### Seller Centre
![Seller Centre](screenshots/seller-desktop.png)

### Login Penjual
![Login penjual](screenshots/seller-login.png)

## Fitur Pembeli

- Hero campaign Year End Sale, New Arrival dengan quick add ukuran, Latest Collections, produk unggulan, Top Picks, Shop the Look
- Katalog 18 produk: filter kategori, ukuran, warna, harga, pencarian dengan saran, sortir, Sale di urutan menu teratas
- Detail produk: warna, ukuran S–XL dengan stok per ukuran, size guide, wishlist, bagikan, ulasan
- Akun pembeli, alamat tersimpan, riwayat pesanan, checkout tamu
- Checkout alamat berjenjang Provinsi → Kota → Kecamatan → Kelurahan → Kode Pos otomatis
- Kurir JNE, J&T, SiCepat, AnterAja, express, instant Jabodetabek, subsidi ongkir transparan di atas Rp 500.000
- Voucher di halaman checkout, pembayaran VA, QRIS, e-wallet, kartu dengan batas 24 jam
- Lacak pesanan kode + email, konfirmasi diterima, ulasan per item dengan foto
- Chat CS lokal, FAQ, terakhir dilihat, format harga Rp dengan spasi

## Fitur Penjual

- Login gate Seller Centre, aturan satu sesi dengan sisi pembeli
- Dashboard KPI dan grafik penjualan, notifikasi stok per ukuran
- CRUD produk dengan matriks stok warna × ukuran
- Pesanan per status, proses, resi, label pengiriman PDF A6 barcode Code128
- Transaksi, payout, ekspor CSV, balas dan sembunyikan ulasan
- Kelola voucher, pengaturan toko

## Catatan

Template statis satu file tanpa build step. Data tersimpan di browser; login, pembayaran, dan label adalah simulasi sisi klien. Pemakaian sungguhan memerlukan backend untuk autentikasi, payment gateway, tarif kurir, dan moderasi ulasan.

## Quality assurance

Manual cross-device QA (mobile phone and desktop) is documented in
[TESTING.md](TESTING.md) — test cases, environments, and checklist — with
real defects found and verified fixed in [BUGS.md](BUGS.md).
