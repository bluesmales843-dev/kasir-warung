# Kasir Warung Sembako — v5.20 (30 Nov 2026)

Dibangun dari v5.19.

## Baru: Dashboard dipisah dari Kasir

- Menu bawah pemilik sekarang: Dashboard, Kasir, Produk, Transaksi,
  Laporan, Lainnya. Dashboard (omzet, laba, target, grafik 7 hari,
  produk terlaris) punya tempat sendiri dan tidak lagi menempel di
  atas tampilan Kasir.
- Tampilan Kasir pemilik sekarang hanya berisi kasir: kolom cari,
  tombol Scan, kategori, produk, dan keranjang — sama seperti yang
  dilihat kasir.
- Pemilik mendarat di Dashboard setelah login; kasir tetap mendarat
  di Kasir. Tab Dashboard tidak muncul untuk kasir.
- Dashboard tetap diperbarui otomatis saat ada transaksi baru dari
  kasir (seperti v5.19), karena tampilannya di-render ulang setiap
  ada data masuk.

## Berubah: suara scan lebih nyaring

- Volume bunyi beep saat scan berhasil naik dari 0,25 menjadi 0,5
  (dua kali lebih keras). Bunyi gagal (nada rendah) ikut sedikit
  lebih nyaring.

## Catatan

- Yang perlu dilakukan pemilik: tutup aplikasi sampai benar-benar
  tertutup, buka lagi, cek di bawah Pengaturan tertulis "Versi
  aplikasi v5.20".
