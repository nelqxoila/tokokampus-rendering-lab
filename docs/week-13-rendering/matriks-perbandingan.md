# Matriks Perbandingan Strategi Rendering Modern

- **Tanggal:** 2026-12-14
- **Penyusun:** Nailah Aqsha Aqila (60900124051)
- **Proyek / Repositori:** TokoKampus Rendering Lab — https://github.com/nelqxoila/tokokampus-rendering-lab

## 1. Tabel Perbandingan

| Dimensi | CSR | SSR | SSG | ISR |
|---|---|---|---|---|
| **Mekanisme** | Server mengirim kerangka HTML dan JS; browser mengambil data dari API lalu menampilkannya | Setiap request: server mengambil data, merender HTML, lalu mengirimnya | HTML dibuat sekali saat build, lalu disajikan apa adanya | HTML dibuat saat build, lalu dibuat ulang di latar belakang setelah masa berlaku habis |
| **Hydration, streaming, caching** | JS menghidupkan halaman, data diambil sesudahnya; cache di browser | HTML di-hydrate; bisa di-stream dengan Suspense; umumnya tanpa cache halaman | Hydration untuk bagian interaktif; cocok di-cache CDN | `revalidate`; stale-while-revalidate: versi lama disajikan sambil versi baru dibuat |
| **LCP** | Lambat bila elemen utama menunggu fetch | Bergantung pada TTFB server; streaming membantu | Umumnya paling cepat | Setara SSG saat disajikan dari cache |
| **INP** | Berisiko bila JS berat | Bergantung pada JS di klien | Bergantung pada JS di klien | Bergantung pada JS di klien |
| **CLS** | Berisiko saat data atau banner muncul belakangan | Rendah bila ruang konten dicadangkan | Rendah bila ukuran elemen ditetapkan | Rendah bila ukuran elemen ditetapkan |
| **SEO** | Rendah–Sedang: konten dari API tidak ada di HTML awal | Tinggi: konten ada di HTML | Tinggi: konten ada di HTML | Tinggi: konten ada di HTML |
| **Beban server** | Render ringan, tetapi API tetap dipanggil | Tinggi: render tiap request | Sangat rendah; waktu build naik seiring jumlah halaman | Rendah: render hanya saat revalidasi |
| **Frekuensi data** | Real-time / per pengguna | Real-time / dinamis | Statis | Periodik |
| **Kelebihan** | Interaktif; server ringan | Data segar; SEO baik | Cepat; murah; mudah di-cache | Cepat; data diperbarui tanpa build ulang |
| **Trade-off** | Konten terlambat; bergantung pada JS | TTFB dan biaya server lebih tinggi | Perlu build ulang untuk perubahan | Data bisa basi sesaat; aturan cache lebih rumit |
| **Halaman cocok** | Keranjang, dashboard akun | Flash sale (/ssr), pencarian | Panduan dan garansi (/ssg), beranda | Katalog produk |
| **Halaman tidak cocok** | Katalog publik: butuh SEO | Panduan: render berulang sia-sia | Stok live: cepat basi | Keranjang: data pribadi tiap pengguna |

## 2. Analisis Trade-off

Tantangan utama TokoKampus adalah menampilkan katalog dengan cepat dan terindeks mesin pencari, tetapi stok tetap cukup segar. CSR membuat daftar produk baru muncul setelah JavaScript berjalan dan API menjawab. SSR menjaga stok selalu baru, tetapi pada pengukuran server butuh sekitar 0,9 detik sebelum mengirim byte pertama. ISR menjadi jalan tengah untuk katalog, dengan risiko stok tertinggal sekitar 30 detik atau lebih.

Karena itu tidak ada satu strategi untuk semua halaman. Interaktivitas (INP) juga tidak selesai hanya dengan mengganti strategi rendering: komputasi sinkron saat klik harus dihapus atau dipindahkan dari main thread.

## 3. Referensi
- Next.js — Rendering dan Caching: https://nextjs.org/docs
- Core Web Vitals: https://web.dev/articles/vitals
