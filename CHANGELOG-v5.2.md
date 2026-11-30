# Kasir Warung Sembako — v5.2 (30 Nov 2026)

Dibangun dari v5.1, hanya alur bayar & struk yang berubah. Semua fitur v5/v5.1
tetap (dashboard pemilik, laba per produk, pencarian transaksi, nilai stok,
batas piutang, data contoh).

## Baru: satu tombol "Bayar & Cetak"

- Layar pembayaran kini hanya punya satu tombol aksi: **Bayar & Cetak**
  (menggantikan "Simpan transaksi"). Tombol "Kembali" tetap ada.
- Setelah ditekan, dalam satu langkah:
  1. Transaksi disimpan seperti biasa (stok berkurang, piutang tercatat,
     batas piutang tetap dicek).
  2. **Gambar struk otomatis tersimpan ke akun pemilik** — struk diubah
     jadi gambar JPG (lebar maks 420 px) dan masuk daftar `struks` yang
     ikut tersinkron lewat Supabase ke HP pemilik, sama seperti transaksi
     dan stok. Kalau sinkron belum tersambung, gambar menunggu di HP kasir
     dan terkirim otomatis begitu sinkron aktif. Statusnya terlihat di
     layar struk ("tersimpan — dikirim ke akun pemilik" / "menunggu sinkron").
  3. **Struk otomatis tercetak** — kalau printer Bluetooth sudah
     dipasangkan di Pengaturan, struk langsung dikirim ke printer itu.
     Kalau belum ada printer Bluetooth, dialog cetak sistem langsung
     terbuka (pilih printer thermal / "Simpan sebagai PDF").
- Layar struk setelah bayar kini hanya berisi pratinjau struk, status
  penyimpanan, tombol **Selesai**, dan tombol kecil **Cetak ulang**
  (jaga-jaga kalau cetakan pertama gagal).
- Melihat struk lama dari Riwayat Transaksi tidak berubah: tetap ada
  Cetak, Cetak Bluetooth, dan Kirim WhatsApp.

## Baru: galeri struk di HP pemilik

- Menu Transaksi (pemilik) kini menampilkan kartu **"Gambar struk dari
  kasir"** di atas riwayat transaksi: 20 struk terbaru sebagai thumbnail.
- Ketuk gambar untuk melihat ukuran penuh, lengkap dengan nomor, waktu,
  kasir, dan total — plus tombol **Unduh gambar**.

## Batasan yang perlu diketahui

- Hanya **50 gambar struk terbaru** yang disimpan di tiap HP (agar
  penyimpanan HP tidak penuh). Struk yang lebih lama tetap tercatat
  sebagai transaksi biasa dan bisa dicetak ulang dari Riwayat Transaksi.
- Gambar struk sampai ke pemilik **lewat sinkronisasi Supabase** — HP
  kasir dan HP pemilik harus sudah terhubung dengan kode sambung yang
  sama (HP kasir memang wajib tersambung untuk bisa login).
- Cetak Bluetooth otomatis hanya jalan untuk printer Bluetooth LE yang
  sudah dipasangkan. Printer Bluetooth klasik tetap tidak bisa dipakai
  langsung dari aplikasi (keterbatasan browser).
- Seperti biasa: belum diuji di browser sungguhan — coba dulu satu
  transaksi kecil, periksa struk tercetak dan galeri struk di HP pemilik.
