# Multi-Engine Email Scraper v2.0 ⚡

Scraper email interaktif berbasis command-line dengan dukungan proxy dan multi-mesin pencari (Google, Bing, DuckDuckGo, Yandex).

![Screenshot](script.png)

## Fitur 🚀
- **Multi-Engine Search**: Mencari email dari Google, Bing, DuckDuckGo, dan Yandex secara bersamaan.
- **Proxy Support**: Fitur manajemen proxy bawaan (Load, Check, Filter Proxy Aktif, & Rotasi otomatis).
- **Interactive Menu**: Tampilan CLI yang interaktif, bersih, berwarna, dan mudah dinavigasi.
- **Anti-Rate Limit**: Pengaturan rentang jeda waktu (delay min-max) secara acak.
- **Auto-Save**: Hasil email scraping yang bersifat unik langsung tersimpan ke file tujuan.

## Instalasi 🛠️

1. Buka terminal atau command prompt, lalu clone repositori ini:
   ```bash
   git clone https://github.com/aceptriana/email-scraper.git
   cd email-scraper
   ```

2. Install pustaka (library) yang dibutuhkan:
   ```bash
   pip install -r requirements.txt
   ```

3. Jalankan script:
   ```bash
   python email-scaper.py
   ```

## Penggunaan 💡
1. **Menu Settings**: Atur target domain email (contoh: `example.com`), batas maksimal halaman per dork, delay acak, dan nama file output.
2. **Menu Proxy**: (Opsional) Muat file proxy (`proxy.txt`), periksa *latency* dan IP asli, lalu aktifkan mode proxy untuk menghindari pemblokiran (*rate limit*).
3. **Search Engines**: Centang search engine yang ingin diaktifkan.
4. **Start Scraping!**: Duduk manis dan biarkan script bekerja mencari data email untuk Anda.
5. **View Results**: Melihat hasil email yang didapat dan mengelolanya.

## Syarat Sistem
- Python 3.7+
- Library `requests` dan `beautifulsoup4` (diinstal via `requirements.txt`)

## Disclaimer ⚠️
Script ini dibuat murni untuk tujuan edukasi, riset, dan bug bounty. Segala penyalahgunaan dari tool ini menjadi tanggung jawab penuh pengguna.

---
**Created by [aceptriana](https://github.com/aceptriana)**
