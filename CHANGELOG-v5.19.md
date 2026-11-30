# Kasir Warung Sembako — v5.19 (30 Nov 2026)

Dibangun dari v5.18.

## Perbaikan: dashboard pemilik langsung ikut berubah saat kasir jualan

- Penyebabnya: aplikasi sebenarnya sudah sinkron tiap 10 detik, tapi
  setelah data baru dari kasir masuk, yang diperbarui hanya daftar
  produk. Angka di dashboard pemilik (omzet hari ini, laba, jumlah
  transaksi, target harian) tidak ikut diperbarui, jadi baru berubah
  setelah aplikasi ditutup dan dibuka lagi.
- Sekarang dashboard pemilik ikut diperbarui setiap kali ada data
  baru dari kasir, paling lambat sekitar 10 detik, tanpa perlu
  menutup aplikasi. Daftar produk tetap diperbarui seperti biasa.
- Kalau sedang mengisi form (popup terbuka), pembaruan ditunda supaya
  tidak mengganggu yang sedang diketik.

## Catatan

- Yang perlu dilakukan pemilik: tutup aplikasi sampai benar-benar
  tertutup, buka lagi, cek di bawah Pengaturan tertulis "Versi
  aplikasi v5.19".
