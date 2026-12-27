# BelanjaKu RM — PWA

Aplikasi pengurusan perbelanjaan bulanan dalam Bahasa Melayu. Versi ini menyimpan data secara setempat menggunakan IndexedDB dan boleh digunakan secara luar talian selepas dibuka kali pertama.

## Kategori perbelanjaan
Bil Air, Bil Elektrik, Barang Dapur, Internet, Line Telefon, Minyak Kereta, Kredit Kad, Netflix, Google, Travel, Kereta, Simpanan Bank dan Lain-lain. Setiap kategori diasingkan sebagai pilihan tersendiri.

## Gaji dan baki wang
Masukkan jumlah gaji bulanan di Tetapan. Dashboard mengira baki wang sebagai gaji bulanan + pendapatan tambahan yang direkodkan - jumlah perbelanjaan bulan semasa. Had bajet bulanan ialah tetapan berasingan untuk amaran 80% dan 100%.

## Jalankan secara lokal
PWA dan service worker memerlukan `localhost` atau HTTPS. Dalam folder projek:
```bash
python -m http.server 8000
```
Buka `http://localhost:8000` pada Chrome.

## Pasang pada Android
1. Terbitkan semua fail ini ke hosting HTTPS (contoh GitHub Pages).
2. Buka URL aplikasi menggunakan Chrome Android.
3. Pilih menu ⋮ > **Add to Home screen / Install app**.
4. Selepas fail pertama dimuat turun, aset aplikasi dicache untuk penggunaan luar talian.

## Struktur
- `index.html` — paparan responsif, dashboard, borang dan navigasi.
- `app.js` — logik aplikasi, IndexedDB, transaksi, bajet, CSV dan sandaran.
- `manifest.json` — metadata pemasangan PWA.
- `sw.js` — cache aset untuk offline-first.
- `icon.svg` — ikon aplikasi.

## Nota
- Gaji bulanan boleh diubah pada bila-bila masa melalui Tetapan.
- Baki dashboard = gaji bulanan + pendapatan tambahan direkodkan - perbelanjaan bulan semasa.
- Had bajet keseluruhan dan had kategori boleh ditetapkan berasingan.
- Rekod berulang ditandakan untuk rujukan; ia tidak dijana automatik.
- Eksport CSV boleh dibuka menggunakan Excel. Sandaran JSON boleh dipulihkan.
- Data kekal pada browser/peranti yang sama; versi ini belum menyambungkan Firebase Cloud Sync. Buat sandaran JSON secara berkala.
