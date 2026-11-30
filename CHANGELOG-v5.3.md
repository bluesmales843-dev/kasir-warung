# Kasir Warung Sembako — v5.3 (30 Nov 2026)

Dibangun dari v5.2. Semua fitur v5–v5.2 tetap.

## Baru: pemilik bisa menghapus gambar struk & catatan transaksi

Hanya pemilik yang melihat tombol-tombol ini (kasir tidak).

### Hapus gambar struk

- Buka menu Transaksi → kartu "Gambar struk dari kasir" → ketuk gambar →
  tombol **Hapus gambar**.
- Hanya gambarnya yang dihapus; transaksinya tetap tercatat dan bisa
  dicetak ulang dari Riwayat Transaksi.
- Penghapusan ikut tersinkron ke HP kasir (gambarnya hilang di sana juga).

### Hapus catatan transaksi

- Di Riwayat Transaksi, tiap baris kini punya tombol **✕** di samping
  tombol Struk. Tombol **Hapus transaksi** juga ada di dalam tampilan
  struk (saat membuka struk dari riwayat).
- Sebelum dihapus selalu ada konfirmasi yang menjelaskan akibatnya:
  - Data hilang dari laporan dan tidak bisa dikembalikan.
  - Kalau transaksi itu bon, piutangnya ikut terhapus (cicilan yang sudah
    dibayar tetap tercatat).
  - **Stok TIDAK dikembalikan otomatis.** Kalau mau kembalikan stok,
    batalkan dulu transaksinya (fitur Batal), baru hapus catatannya.
    Menghapus transaksi yang sudah BATAL aman: stoknya sudah dikembalikan
    saat dibatalkan.
- Menghapus transaksi otomatis menghapus gambar struk yang terhubung
  dengannya. Penghapusan ikut tersinkron ke HP kasir.

## Catatan

- Belum diuji di browser sungguhan — coba hapus satu transaksi percobaan
  (misalnya yang sudah BATAL) dan periksa laporan serta stoknya.
