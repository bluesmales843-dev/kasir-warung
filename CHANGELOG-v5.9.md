# Kasir Warung Sembako — v5.9 (30 Nov 2026)

Dibangun dari v5.8.

## Perbaikan: tombol "Percantik semua foto" tidak terlihat berubah

Penyebabnya ketemu: rumus percantik di v5.8 salah urutan — kontras
dihitung sebelum pencerahan, sehingga foto yang gelap (mis. lavenda)
malah makin gelap dan warnanya hilang. Urutannya kini dibalik:
diterangkan dulu (gamma), baru warna dihidupkan dan kontras ditambah
secara lembut, lalu dipertajam. Sudah diuji hitungannya: piksel gelap
(60,50,40) yang di v5.8 jadi (67,36,3) kini jadi (83,62,40) — lebih
terang tanpa ada warna yang hilang.

- Potong otomatis 4:3 tetap seperti v5.8.
- Pengaturan kini menampilkan **"Versi aplikasi v5.9"** di bagian
  bawah, supaya jelas aplikasi yang berjalan sudah yang terbaru.
- Setelah menekan "Percantik semua foto", aplikasi langsung pindah ke
  layar Kasir supaya hasilnya langsung terlihat, tidak diam di
  Pengaturan.

## Yang perlu dilakukan pemilik

Tutup aplikasi sampai benar-benar tertutup (geser dari recent apps),
lalu buka lagi. Cek di Pengaturan bagian bawah: harus tertulis
"Versi aplikasi v5.9". Kalau masih versi lama, tutup dan buka lagi
sekali. Setelah itu tekan "Percantik semua foto" dan lihat layar
Kasir — foto lavenda, Divo, dan mie sedap harus tampak lebih terang
dan terpotong rapi.
