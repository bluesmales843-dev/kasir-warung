# Kasir Warung Sembako — v5.4 (30 Nov 2026)

Dibangun dari v5.3.

## Dihapus: simpan gambar struk

Atas permintaan pemilik, gambar struk tidak lagi disimpan:

- Setelah Bayar & Cetak, struk **tidak lagi diubah jadi gambar** dan tidak
  lagi dikirim ke HP pemilik. Yang tetap jalan: transaksi tersimpan dan
  struk otomatis tercetak (printer Bluetooth yang sudah dipasangkan, atau
  dialog cetak sistem).
- Kartu **"Gambar struk dari kasir"** di menu Transaksi dihapus.
- Koleksi `struks` tidak lagi disinkronkan. Gambar struk lama yang masih
  tersimpan di HP dibersihkan otomatis begitu aplikasi dibuka.
- Tombol **Hapus gambar struk** ikut hilang bersama galerinya.

## Yang tetap

- Struk tiap transaksi tetap bisa dibuka dari tombol **Struk** di Riwayat
  Transaksi (dibuat ulang dari data transaksi).
- **Hapus catatan transaksi** (tombol ✕ di riwayat, dan di dalam tampilan
  struk) tetap ada, khusus pemilik, lengkap dengan konfirmasinya.
- Kirim struk lewat WhatsApp sebagai gambar tetap ada (dibuat saat itu
  juga, tidak disimpan).
