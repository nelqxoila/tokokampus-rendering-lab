# Laporan Baseline Profiling — TokoKampus

**Penyusun:** Nailah Aqsha Aqila (60900124051)  
**Tanggal:** 14 Desember 2026

**Kondisi uji:** build produksi (`npm run build && npm start`) di localhost, Chromium headless. Lighthouse mode Navigation, Mobile (throttling simulasi), median 3 kali. INP: satu kali klik tombol keranjang dengan CPU 4x slowdown, tanpa throttling jaringan.

| Rute | Skor Performance / SEO | LCP (s) | TBT (ms) | CLS | TTFB (ms) |
|---|---|---|---|---|---|
| /baseline-csr (CSR) | 96 / 100 | 0,92 | 39 | 0,122 | 12 |
| /ssg | 100 / 100 | 1,45 | 70 | 0 | 1 |
| /isr | 100 / 100 | 1,03 | 65 | 0 | 1 |
| /ssr | 100 / 100 | 1,42 | 78 | 0 | 913 |
| /streaming | 99 / 100 | 1,46 | 114 | 0 | 18 |

**INP /baseline-csr:** 320 ms (kategori *needs improvement*, 200–500 ms).

![Lighthouse](./lighthouse-baseline-csr.png)
![Flame chart](./performance-flamechart-csr.png)

Tabel berisi median 3 pengukuran; gambar Lighthouse adalah satu pengukuran terpisah, sehingga angkanya bisa sedikit berbeda (LCP 1,0 s; TBT 70 ms). Gambar kedua adalah visualisasi dari `trace-klik-keranjang.json` (long task 317 ms saat klik), bukan tangkapan layar DevTools.

## Hambatan utama
1. **Main thread terblokir saat klik.** `simulateHeavyClientWork()` menjalankan loop sinkron 280 ms, sehingga layar baru diperbarui sekitar 320 ms setelah klik.
2. **Layout shift.** Banner promo disisipkan 1,8 detik setelah mount tanpa ruang cadangan, sehingga konten terdorong (CLS 0,122, batas baik 0,1).
3. **Daftar produk terlambat.** Data baru diambil lewat `useEffect` setelah JavaScript berjalan, lalu menunggu API 1,5 detik. HTML awal tidak memuat produk.

## Catatan pembacaan data
- LCP /baseline-csr terlihat baik karena elemen LCP yang terukur adalah **paragraf pembuka**, yang sudah ada di HTML awal. LCP tidak mengukur kapan daftar produk muncul.
- Halaman `"use client"` tetap di-*prerender* Next.js sebagai kerangka HTML; hanya datanya yang diambil di klien.
- Selisih LCP antar-rute kecil dan berubah-ubah antar pengukuran, jadi tidak cukup untuk menyimpulkan rute mana yang lebih cepat. Simulasi Lighthouse di localhost juga kurang mencerminkan jeda server: TTFB /ssr sekitar 0,9 detik.
- /streaming mengirim byte pertama sekitar 11 ms, sedangkan respons lengkap (termasuk ulasan) sekitar 1,8 detik.
