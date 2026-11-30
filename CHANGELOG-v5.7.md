# Kasir Warung Sembako — v5.7 (30 Nov 2026)

Dibangun dari v5.6.

## Diubah: efek kartun diganti percantik foto

- Efek kartun dari v5.6 dihapus atas permintaan pemilik: foto produk
  kini **dipercantik, bukan dikartunkan** — otomatis dipercerah,
  kontras dan warnanya dihidupkan, lalu dipertajam, supaya tampil
  bersih dan menarik seperti foto produk kemasan di katalog.
- Foto asli tetap tersimpan (`p.img`); versi yang dipercantik disimpan
  terpisah (`p.enh`) dan ikut tersinkron ke HP lain. Kartu produk,
  keranjang, tabel produk, dan hasil scan foto menampilkan versi yang
  dipercantik.
- Pengaturan (menu Lainnya → Pengaturan → "Foto produk dipercantik"):
  tombol Nyala/Mati untuk menampilkan foto asli lagi, dan tombol
  **Percantik semua foto** untuk mempercantik foto-foto produk lama.
- Versi kartun lama dari v5.6 (kalau sempat tersimpan) dibersihkan
  otomatis saat aplikasi dibuka.
- Scan foto tetap memakai foto asli, jadi akurasinya tidak berubah.

## Catatan

- Belum diuji di browser sungguhan — coba unggah satu foto produk
  dulu dan lihat hasilnya di kartu kasir. Kalau masih kurang cerah
  atau terlalu tajam, kekuatannya bisa disetel lagi.
