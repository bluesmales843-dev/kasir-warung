# Kasir Warung Sembako — v5 (fitur pemilik)

Dibangun dari file asli v4 (`index-v4-asli.html`, 141.707 byte) dengan edit presisi
(skrip `build_v5.py` — jalankan ulang untuk membangun kembali `index.html` dari
file asli). Tidak ada fungsi v4 yang dihapus atau ditulis ulang: kasir, scan
barcode/foto/otomatis, satuan/grosir, timbang kg, diskon, tahan transaksi,
Tunai/QRIS dinamis/Transfer, utang-bon, struk thermal/Bluetooth/WhatsApp,
produk + CSV + label Code128, stok, pelanggan, keuangan/tutup kas, laporan lama,
pengaturan, log, sinkron Supabase, dan login PIN semuanya dipertahankan.
Key localStorage tetap `kasir_warung_db_v1`; perubahan skema hanya aditif.

## v5.1 — Dashboard pemilik lebih modern (30 Nov 2026)

Hanya tampilan dashboard pemilik yang diubah (fungsi `sm()` + CSS baru di blok
`<style id="v5dash">`). Semua angka, rumus, fungsi lain, dan data tidak berubah.
Cadangan v5 tersimpan di `index-v5.html`.

### Yang berubah secara visual
- **Hero kaca (glass) baru:** sapaan sesuai jam ("Selamat pagi/siang/sore/malam,
  [nama]") + tanggal lengkap, omzet hari ini besar, badge naik/turun vs kemarin
  (▲ +20% / ▼ −10%), laba + transaksi + rata-rata per transaksi, progress bar
  target harian yang beranimasi halus, dan ringkasan metode bayar hari ini
  (mis. "Tunai Rp300.000 · QRIS Rp150.000").
- **Kartu KPI responsif** (2 kolom di HP, 4 di desktop, bisa diklik):
  Omzet, Laba kotor (dengan margin %), Transaksi (dengan rata-rata), dan Total
  piutang (dengan nama pelanggan piutang terbesar).
- **Grafik 7 hari baru (SVG):** batang berujung membulat dengan gradien warna
  toko, garis grid halus, nilai di atas tiap batang ("125 rb", "2,5 jt"), hari
  ini ditonjolkan, label hari singkat (Sen/Sel/Rab/...), plus total 7 hari.
- **Terlaris hari ini:** peringkat 1–3 dengan bar progres proporsional
  terhadap yang terlaris.
- **Perlu perhatian:** tiga kartu peringatan yang bisa diklik — stok menipis
  (dengan nama produk), kedaluwarsa < 7 hari (dengan nama produk), dan piutang
  terbesar — menuju menu Stok / Pelanggan.
- **Aksi cepat:** Tambah Produk, Lihat Laporan, Cek Stok, Tagih Piutang.
- **Empty state:** kalau belum ada transaksi hari ini, hero tetap menampilkan
  omzet Rp0 dengan pesan ajakan berjualan, grafik 7 hari tetap tampil.
- Mengikuti warna toko (`--p`) dan tema terang/gelap; animasi dimatikan saat
  `prefers-reduced-motion` aktif.

### Yang tetap sama
Semua perhitungan lama (omzet, laba kotor, transaksi, piutang, stok menipis,
kedaluwarsa < 7 hari, 3 terlaris, grafik 7 hari, target Rp500.000) dan semua
fungsi lain (kasir, scan, pembayaran, QRIS, struk/Bluetooth, produk, stok,
pelanggan, keuangan, laporan, pengaturan, sinkron Supabase, login PIN).
Perhitungan turunan baru yang ditambah: omzet kemarin + persen vs kemarin
(kalau kemarin 0 dan hari ini ada penjualan: "Penjualan pertama hari ini";
kalau dua-duanya 0: "— vs kemarin", tidak pernah NaN), rata-rata transaksi,
dan metode pembayaran hari ini.

### Cara melihatnya
Buka `index.html`, masuk sebagai **Pemilik — PIN 1234**, dan lihat menu Kasir.
(Kasir 1 — PIN 0000 — tidak melihat dashboard ini.)

### Pengujian v5.1 (statis — bukan di browser sungguhan)
- `node --check` pada keempat blok `<script>`: **semua lolos**.
- Grep: `sm()` tepat 1 definisi; `pay`, `receipt`, `qrisDyn`, `btc`, `sync`,
  `pf`, `go2` masih ada. Diff terhadap `index-v5.html` menunjukkan hanya
  fungsi `sm()` dan blok `<style id="v5dash">` yang berubah.
- Smoke test rumus turunan di Node: 600rb vs 500rb → "▲ +20% vs kemarin";
  0 vs 500rb → "▼ −100%"; 100rb vs 0 → "Penjualan pertama hari ini";
  0 vs 0 → "— vs kemarin"; format nilai: 0, 850, "125 rb", "2,5 jt".
- **Belum diuji di browser sungguhan.**

## Cara membuka
Buka `index.html` di browser (Chrome Android disarankan untuk scan kamera dan
printer Bluetooth). Masuk dengan:
- **Pemilik — PIN 1234** (semua fitur v5 di bawah hanya untuk pemilik)
- **Kasir 1 — PIN 0000**

Data lama tetap bisa dipakai: field baru (`target`, `limit`, `sample`) punya
default saat tidak ada (`db.set.target` dimigrasikan ke 500000 saat dibuka).

## Yang baru

### 1. Dashboard pemilik (menu Kasir, hanya pemilik)
Di atas kasir, di bawah kartu omzet hari ini:
- **Grafik batang mini omzet 7 hari terakhir** — dihitung dari transaksi yang
  tidak batal, per tanggal.
- **Target omzet harian** — progress bar omzet hari ini vs target, beserta
  persen dan sisa kekurangannya. Default Rp500.000; ubah di
  Pengaturan → "Target & data contoh" → tombol "Target harian".
- **Kartu ringkasan pemilik** — 3 produk terlaris hari ini, jumlah produk stok
  menipis, jumlah produk kedaluwarsa < 7 hari, total piutang, dan pelanggan
  dengan piutang terbesar.

### 2. Laporan (menu Laporan, periode yang dipilih)
- **Tabel "Laba per produk"** — per produk: qty terjual, omzet, modal, laba
  kotor, margin %. Diurutkan dari laba terbesar. Ada tombol **Export CSV laba**
  (`laba-per-produk.csv`).
- **Ringkasan per kasir** — per kasir: jumlah transaksi dan omzet pada periode
  yang dipilih.

### 3. Transaksi (menu Transaksi, diperbaiki)
- Layout baris diperbaiki: sebelumnya nama, tanggal, dan total menumpuk;
  sekarang baris flex yang rapi dengan tombol Struk.
- **Kolom cari** (no transaksi / nama pelanggan / nama kasir),
  **filter tanggal dari–sampai**, dan **filter status** (Semua / Lunas / Bon /
  Batal).
- **Transaksi batal (void) kini tampil** dengan label merah BATAL dan tetap
  bisa dilihat struknya. Transaksi bon menampilkan sisa utangnya.
- **Export CSV** transaksi yang sedang difilter (maks 500 baris).

### 4. Stok (menu Stok)
- Kartu **Daftar stok** di atas: **kolom cari** produk/kode, **sortir**
  (Nama / Stok tersedikit / Nilai stok), nilai stok per produk (stok × modal),
  dan **total nilai stok** semua produk.
- Kartu lama tetap ada: stok menipis, saran belanja, kedaluwarsa, riwayat stok.

### 5. Piutang / pelanggan (menu Pelanggan)
- Form pelanggan kini punya **"Batas piutang (Rp, 0 = tanpa batas)"**.
- Daftar pelanggan **diurutkan dari piutang terbesar** dan menampilkan:
  batas piutang, sisa batas, dan tanggal bon terakhir.
- **Peringatan batas piutang:** saat menyimpan transaksi bon baru yang membuat
  piutang pelanggan melewati batasnya, muncul konfirmasi berisi piutang
  sekarang dan bon baru — pemilik bisa tetap lanjut dengan menekan OK.

### 6. Data contoh (Pengaturan → "Target & data contoh", pemilik saja)
- **Isi data contoh** — setelah konfirmasi, menambahkan 12 produk sembako
  realistis (Beras Premium 5kg Rp65.000, Minyak Goreng 1L Rp42.000, Gula Pasir
  1kg Rp18.500, Telur Ayam 1kg Rp30.000, Mie Instan Rp3.500, Kopi Bubuk
  Rp13.500, Teh Celup Rp7.500, Sabun Mandi Rp5.000, Sampo Sachet Rp1.500,
  Susu Kental Manis Rp14.500, Garam Rp6.500, Kecap Manis Rp25.000 — beserta
  harga modal dan stok wajar) dan 3 pelanggan contoh (Bu Ani tanpa batas,
  Pak Budi batas Rp200.000, Bu Sari batas Rp100.000). Produk dengan kode yang
  sama tidak diduplikat.
- **Hapus data contoh** — menghapus semua produk/pelanggan yang ditandai
  contoh (`sample=1`).

### 7. PWA
- `index.html` tetap merujuk `manifest.webmanifest`, `icon-192.png`, dan
  `sw.js` (sudah ada di v4).
- Dibuatkan **icon-192.png dan icon-512.png** (latar teal #0f766e, ikon
  tas belanja putih) dan `sw.js` cache-first sederhana, jadi aplikasi bisa
  dipasang dan dibuka offline setelah sekali dibuka.

## File di folder ini
- `index.html` — aplikasi v5.1 (162.082 byte, 1.665 baris)
- `index-v5.html` — cadangan v5 sebelum dashboard modern, tidak diubah
- `index-v4-asli.html` — salinan asli v4, tidak diubah
- `build_v5.py` — skrip build yang dapat diulang
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`
- `CATATAN-PENGEMBANGAN.md` — catatan analisis v4
- `CHANGELOG-v5.md` — file ini

## Pengujian yang dilakukan (statis — bukan di browser sungguhan)
- `node --check` pada **keempat blok `<script>`** di `index.html`: **semua
  lolos** setelah perbaikan.
- Dua syntax error ditemukan dan diperbaiki saat build: (1) kurung kurawal
  berlebih di akhir `V.stok`, (2) urutan kurung tidak seimbang di `trxCsv`.
- Satu bug logika ditemukan lewat smoke test dan diperbaiki: margin % di
  "Laba per produk" sempat `NaN` karena `o.lb` dibaca sebelum dihitung;
  setelah perbaikan, contoh Beras memberi margin 15,38% dan Gula 13,51%.
- Grep: semua fungsi lama masih ada (`pay`, `receipt`, `done`, `qrisDyn`,
  `btc`, `sync`, `cam`, `ascan`, `fscan`, `V.laporan`, `V.stok`,
  `V.pelanggan`, `V.transaksi`, `V.kasir`, `V.produk`, `V.keuangan`,
  `V.atur`, `qrisSet`, `btp`, `rcWa`); tiap fungsi baru terdefinisi tepat
  satu kali.
- Keseimbangan tag HTML dicek dengan `HTMLParser`: tidak ada tag tak
  tertutup. Urutan definisi `lpr`/`pkr` sebelum dipakai di `V.laporan`
  terverifikasi. Data contoh terverifikasi: 12 produk, 3 pelanggan.
- **Belum diuji di browser sungguhan**: belum ada klik/tap, scan kamera,
  cetak Bluetooth, QRIS, atau sinkron Supabase yang dijalankan. Sebelum
  dipakai jualan, coba dulu dengan data contoh, buat 1–2 transaksi, lalu
  cek dashboard, laporan, dan menu Transaksi.
