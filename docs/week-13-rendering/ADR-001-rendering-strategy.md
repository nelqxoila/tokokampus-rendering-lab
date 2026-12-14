# ADR-001: Pemilihan Strategi Rendering Modern

- **Tanggal:** 2026-12-14
- **Penyusun:** Nailah Aqsha Aqila (60900124051)
- **Proyek / Repositori:** https://github.com/nelqxoila/tokokampus-rendering-lab

## 1. Context

- **Jenis aplikasi:** e-commerce untuk mahasiswa.
- **Kebutuhan SEO:** tinggi untuk beranda, katalog, detail produk, dan panduan; rendah untuk keranjang.
- **Karakteristik data:** panduan jarang berubah; katalog berubah berkala; stok flash sale harus segar; ulasan lambat diambil.

Temuan baseline (rincian di `baseline-profiling/`):

| Rute | Strategi awal | LCP (s) | INP (ms) | CLS | Bottleneck |
|---|---|---|---|---|---|
| /baseline-csr | CSR | 0,92 | 320 | 0,122 | Loop sinkron saat klik, banner terlambat, produk menunggu fetch |

## 2. Decision

Kami memilih *hybrid rendering*:

| Halaman | Strategi | Teknik pendukung |
|---|---|---|
| / (beranda) | SSG | CDN caching |
| /ssg (panduan) | SSG | CDN caching |
| Katalog (pengganti /baseline-csr, seperti /isr) | ISR | `revalidate = 30`; tombol keranjang sebagai Client Component kecil |
| /ssr (flash sale) | SSR | `force-dynamic`; tambahkan streaming agar kerangka halaman tampil dulu |
| /streaming (detail produk) | SSR + Streaming | Suspense untuk ulasan |
| Keranjang (rencana) | CSR | State di klien, code splitting |

## 3. Justification

1. **Beranda dan panduan (SSG):** konten jarang berubah, ada di HTML sejak awal (baik untuk SEO), tanpa render per request.
2. **Katalog (ISR):** produk ada di HTML tanpa menunggu fetch di klien. /isr mencatat CLS 0 dan TTFB sekitar 1 ms saat cache tersedia. Data tertinggal sebentar masih dapat diterima untuk katalog.
3. **Flash sale (SSR):** kesegaran stok lebih penting daripada TTFB (terukur 913 ms).
4. **Detail produk (streaming):** informasi utama tidak menunggu ulasan 1,8 detik (byte pertama sekitar 11 ms).
5. **Keranjang (CSR):** data pribadi dan interaktif, tidak perlu diindeks.

## 4. Consequences

**Positif:** produk terindeks lebih andal, beban server katalog turun, halaman publik tidak menunggu data lambat.

**Trade-off dan mitigasi:**
- *Stok katalog bisa basi.* Mitigasi: on-demand revalidation saat stok berubah, dan validasi stok di server saat checkout.
- *SSR menambah beban server dan TTFB.* Mitigasi: batasi pada flash sale, percepat query, pantau TTFB.
- *INP tidak otomatis membaik dengan ISR.* Mitigasi: hapus loop sinkron; pekerjaan berat dipindah ke Web Worker.
- *Banner tetap bisa memicu CLS.* Mitigasi: sediakan ruang dengan tinggi tetap, atau render banner sejak awal.

Perbaikan di atas adalah rencana; dampaknya belum diukur.

## 5. Referensi & Lampiran
- [Matriks perbandingan](./matriks-perbandingan.md)
- [Hasil baseline profiling](./baseline-profiling/laporan-profiling.md)
