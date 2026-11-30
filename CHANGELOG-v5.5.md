# Kasir Warung Sembako — v5.5 (30 Nov 2026)

Dibangun dari v5.4. **Tidak ada fitur yang berubah** — ini murni perapian.

## Kode yang dirapikan

- Dihapus 3 fungsi JavaScript yang terbukti tidak pernah dipakai:
  `idc()` (diskon per barang), `pu()` dan `pw()` (parser string satuan
  dan harga grosir lama; form produk sekarang memakai array terstruktur).
- Dihapus 40 aturan CSS mati dari dashboard lama (v5) dan draf dashboard
  sebelum v5.1 final (`.dashboard-card`, `.hero-card`, `.quick-row`,
  `.v5-bar`, `.v5-chart`, dan lain-lain), plus deklarasi CSS yang tertimpa
  aturan lain berselektor sama.
- Aturan di `@media print`, `@media (min-width:...)`, dan `@keyframes`
  sengaja tidak disentuh.

## Tampilan

- **Tidak ada perubahan visual.** Peta deklarasi CSS efektif
  sebelum/sesudah dibandingkan dan hasilnya identik. Yang berubah hanya
  keterbacaan file saat mengedit.
- Ukuran file: 163.720 → 156.836 byte (−6.884 byte).

## Verifikasi

- `node --check` ke-4 blok script lolos; selisih dengan aplikasi karyawan
  tetap hanya 7 perbedaan lockdown. Semua fitur v5–v5.4 dicek masih ada
  (Bayar & Cetak + auto-cetak, hapus transaksi, void, QRIS, cetak
  Bluetooth, kirim struk WA, sinkron, batas piutang, backup/restore,
  data contoh).
- Laporan lengkap: `RAPIH-v5.5.md` (hanya di folder kerja, tidak ikut
  di-push ke GitHub).
