# Kasir Warung Sembako — v5.22 (30 Nov 2026)

Dibangun dari v5.21.

## Perbaikan: Dashboard pemilik sekarang diperbarui langsung

- Penyebab keluhan kemarin akhirnya ketemu: datanya sebenarnya
  sudah sampai di HP pemilik (makanya muncul setelah aplikasi
  ditutup lalu dibuka lagi), tapi layarnya tidak digambar ulang.
  Penjaga di afterPull() — yang gunanya melindungi ketikan di
  kolom cari dan jendela yang sedang terbuka — menghentikan
  penyegaran untuk SEMUA tampilan, termasuk Dashboard yang tidak
  punya kolom ketikan.
- Sekarang penjaga itu hanya berlaku di tampilan Kasir (supaya
  ketikan dan jendela kasir tetap aman). Dashboard, Produk,
  Transaksi, dan Laporan selalu digambar ulang begitu ada data
  baru dari kasir.
- Pindah menu sekarang juga membuang fokus lama, supaya kolom
  cari yang sempat disentuh tidak menghambat penyegaran berikutnya.

## Cara menguji

- Perbarui ke v5.22 di kedua HP, lalu jualan dari HP kasir dan
  lihat Dashboard pemilik tanpa menutup aplikasi: angkanya
  berubah sendiri dalam sekitar 6 detik.
- Kalau tetap tidak berubah walau sudah ketuk "Perbarui data",
  berarti HP kasir belum mengirim — cek jam "tersinkron" di
  HP kasir.

## Catatan

- Yang perlu dilakukan pemilik: tutup aplikasi sampai benar-benar
  tertutup, buka lagi, cek di bawah Pengaturan tertulis "Versi
  aplikasi v5.22".
