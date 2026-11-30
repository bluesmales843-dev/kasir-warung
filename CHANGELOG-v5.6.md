# Kasir Warung Sembako — v5.6 (30 Nov 2026)

Dibangun dari v5.5.

## Baru: foto produk otomatis jadi kartun

- Setiap foto produk yang diunggah (tambah/edit produk) otomatis diubah
  jadi gaya kartun: warna dipertegas dan diratakan (posterize), lalu
  diberi garis tepi gelap — semuanya diproses di HP sendiri, tanpa
  internet dan tanpa layanan luar.
- Foto asli tetap tersimpan (`p.img`); versi kartunnya disimpan terpisah
  (`p.toon`) dan ikut tersinkron ke HP lain seperti data produk lainnya.
  Kartu produk, keranjang, tabel produk, dan hasil scan foto menampilkan
  versi kartun.
- Foto produk kini disimpan lebih besar (maks 320 px, sebelumnya 160 px)
  supaya hasil kartunnya lebih tajam.
- Pengaturan baru (menu Lainnya → Pengaturan → "Foto produk kartun"):
  tombol Nyala/Mati untuk menampilkan foto asli lagi, dan tombol **Ubah
  semua foto jadi kartun** untuk mengubah foto-foto produk lama yang
  sudah ada.
- Pencocokan scan foto tetap memakai foto asli, jadi akurasinya tidak
  berubah.

## Catatan

- Efek kartun dibuat dengan canvas di browser (haluskan, perkuat warna,
  ratakan warna, deteksi tepi Sobel) — hasilnya beda-beda tergantung foto.
  Foto yang sudah terang dan kontras biasanya paling bagus.
- Belum diuji di browser sungguhan — coba unggah satu foto produk dulu
  dan lihat hasilnya di kartu kasir.
