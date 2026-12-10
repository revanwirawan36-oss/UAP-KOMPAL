# Kelompok 5 - UAP Kompleksitas Algoritma

Analisis periode konsumsi listrik di atas rata-rata: perbandingan Brute Force, Divide and Conquer, dan Kadane
pada dataset UCI Individual Household Electric Power Consumption.

## Isi
- `Kelompok5_UAP_KA.ipynb` : notebook lengkap dengan tujuh bagian:
  01 pemuatan data, 02 prapemrosesan, 03 implementasi dan validasi, 04 pengukuran waktu (spesifikasi mesin, seed, Tabel A),
  05 analisis pertumbuhan (grafik A sampai C, Tabel B Tes Gandakan, Tabel C Uji Rasio Tetap, Tabel D jumlah perbandingan dan kedalaman rekursi),
  06 pencarian periode pada dataset lengkap, 07 analisis kompleksitas, penyebab selisih terhadap teori (Tabel E dan F), rekomendasi, dan kesimpulan.

## Cara menjalankan (Google Colab, disarankan)
1. Buka https://colab.research.google.com lalu pilih File > Upload notebook, unggah `Kelompok5_UAP_KA.ipynb`.
2. Runtime > Change runtime type > CPU.
3. Jalankan semua sel berurutan: Runtime > Run all.
4. Sel pertama mengunduh dataset dari UCI (butuh internet) sehingga tidak ada berkas data yang perlu disiapkan.

## Cara menjalankan (lokal, VS Code / Jupyter)
- Python 3.10 atau lebih baru dengan paket `pandas`, `numpy`, `matplotlib`, `jinja2`, `ipython`, dan `jupyter`.
- Koneksi internet untuk mengunduh dataset UCI.
- Sel pengukuran spesifikasi mesin membaca `/proc/cpuinfo` dan `/proc/meminfo`, sehingga bagian itu hanya berjalan di Linux/Colab.
  Di Windows/macOS, ganti sel tersebut dengan spesifikasi mesin yang dipakai.

## Catatan reproduksibilitas
- Seed acak: `2026`.
- Ukuran uji: 500, 1.000, 2.000, 4.000, 8.000 bacaan pertama dari segmen kronologis terpanjang; 5 ulangan per kondisi, diambil waktu terkecil.
- Waktu eksekusi bergantung pada mesin dan kondisi runtime; jumlah perbandingan dan hasil periode bersifat deterministik.
- Hasil acuan pada dataset lengkap: periode 18/12/2007 06:53 sampai 13/01/2008 18:59 (38.167 menit), kelebihan energi 328,28 kWh.
- Spesifikasi mesin pengukuran pada hasil yang dilaporkan: Google Colab CPU, Intel Xeon @ 2,20 GHz, RAM 12,67 GiB, Python 3.13.18.
- Perangkat penyusun kode: ASUS TUF, AMD Ryzen 7 7435HS, RAM 16 GB (tidak dipakai untuk pengukuran waktu).
