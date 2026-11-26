# Gembleb Farma — Rekap Penjualan Obat

Apoteker: apt. Yuneka Saristiana, S.Farm., M.Farm.

Aplikasi web responsif/PWA untuk HP dan komputer. Mencatat tanggal, nama obat/barang, jumlah, harga jual satuan, dan total otomatis.

## Fitur
- Dashboard omzet, unit terjual, jumlah catatan, omzet bulan berjalan.
- Input penjualan dan kalkulasi otomatis (jumlah × harga satuan).
- Daftar penjualan, filter bulan, pencarian nama obat.
- Rekap bulanan/tahunan, bulan omzet tertinggi, rata-rata omzet.
- Grafik tren dan diagram batang omzet.
- Produk terlaris, ekspor CSV, cetak/PDF.
- Unduh cadangan data JSON dan pulihkan data dari file cadangan.
- Dapat dipasang di HP sebagai aplikasi (PWA) setelah dipublikasikan via HTTPS/GitHub Pages.

## GitHub Pages
Unggah semua file dalam folder ini ke root repository `gembleb-farma`: `index.html`, `README.md`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`. Lalu Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.

Buka URL GitHub Pages di Chrome/Edge HP, lalu pilih **Pasang aplikasi di HP** jika muncul. Jika tidak, buka menu browser → **Tambahkan ke layar utama** / **Install app**.

## Backup
Tombol **Unduh cadangan data** menyimpan seluruh transaksi ke JSON. Tombol **Pulihkan data** mengimpor file JSON dan mengganti data lokal yang ada. Ekspor CSV tersedia untuk rekap transaksi/bulanan.

## Catatan
Data disimpan di localStorage browser/perangkat, tidak otomatis tersinkron antarperangkat. Unduh cadangan berkala. Aplikasi merekap omzet, bukan laba (perlu data HPP untuk laba). Gunakan sesuai kebijakan apotek.
