# Kasir Warung Sembako — v5.21 (30 Nov 2026)

Dibangun dari v5.20.

## Berubah: transaksi kasir lebih cepat sampai ke pemilik

- Penyebab keluhan kemarin: sinkron berjalan dengan cara menarik data
  berkala, jadi selalu ada jeda. Kasir mengirim 1,2 detik setelah
  jualan, pemilik menarik tiap 10 detik — jeda terburuk sekitar 11
  detik, makanya terasa belum sampai walau sudah menunggu 10 detik.
- Sekarang pemilik menarik tiap 5 detik, jadi jeda terburuk sekitar
  6 detik.
- Ada tombol baru "↻ Perbarui data" di Dashboard (di bawah tombol
  cepat). Ketuk itu untuk langsung menarik data terbaru tanpa
  menunggu giliran sinkron.
- Kalau setelah ketuk "Perbarui data" transaksi tetap tidak muncul,
  berarti HP kasir belum mengirim: cek di HP kasir apakah tertulis
  "tersinkron" dengan jam terbaru dan apakah transaksinya ada di
  menu Transaksi HP kasir.

## Catatan

- Yang perlu dilakukan pemilik: tutup aplikasi sampai benar-benar
  tertutup, buka lagi, cek di bawah Pengaturan tertulis "Versi
  aplikasi v5.21".
