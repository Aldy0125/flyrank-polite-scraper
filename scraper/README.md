# The Polite Scraper

Tugas BE-05 jalur Backend AI Engineering ini menggunakan Python untuk mengambil data dari [Books to Scrape](https://books.toscrape.com/), situs latihan pengambilan data web. Targetnya adalah 60 buku unik dari tiga halaman pertama katalog beserta halaman rincian masing-masing.

## Pemasangan dan penggunaan

Proyek dibuat dengan Python 3.13 dan memerlukan minimal Python 3.10. Jalankan perintah berikut dari folder utama repositori.

```powershell
python -m pip install requests beautifulsoup4 pydantic
```

```powershell
python scraper/src/main.py
```

Requests mengambil HTML dan Beautiful Soup membacanya langsung karena data buku sudah tersedia pada halaman yang dikirim server. Program menggunakan salinan lokal jika tersedia. Kegagalan satu halaman dicatat agar halaman lainnya tetap bisa diproses.

## Data setiap buku

Program mengambil delapan kolom asli dan menambahkan harga dalam bentuk angka. Pydantic memeriksa hasilnya.

| Kolom | Isi |
|---|---|
| `title` | Judul buku |
| `product_url` | Alamat HTTPS utama produk |
| `price_text` | Harga asli, misalnya `£51.77` |
| `price_gbp` | Harga numerik dalam pound sterling, misalnya `51.77` |
| `availability_text` | Keterangan stok |
| `rating_text` | Penilaian buku |
| `description` | Deskripsi atau `null` |
| `source_page` | Halaman katalog tempat tautan ditemukan |
| `fetched_at` | Waktu pengambilan data |

## Hasil pemeriksaan

- `output/books.json` memuat data yang lolos pemeriksaan.
- `output/errors.json` mencatat data yang gagal beserta alasannya.
- `output/run-report.json` memuat ringkasan proses dan rincian kegagalan.

Hasil berikut berasal dari percobaan dengan salinan HTML lokal. Durasi unduhan langsung dapat berbeda.

```json
{
  "catalogue_pages_processed": 3,
  "discovered_books": 60,
  "detail_pages_processed": 60,
  "pages_fetched": 0,
  "cache_hits": 63,
  "valid_records": 60,
  "invalid_records": 0,
  "failed_pages": 0,
  "failed_page_urls": [],
  "duration_seconds": 0.444
}
```

## Batas penggunaan

Pada 18 Oktober 2026, [robots.txt](https://books.toscrape.com/robots.txt) menghasilkan HTTP 404. Ketiadaan berkas tersebut tidak memberi izin pengambilan data tanpa batas.

- Kenalkan program melalui `User-Agent`, batasi waktu tunggu, dan beri jeda minimal 500 milidetik sebelum setiap permintaan jaringan.
- Periksa status HTTP. Jangan ulangi permintaan yang menghasilkan 403 atau 404.
- Gunakan kembali HTML lokal selama pengembangan. Isinya bisa kedaluwarsa dan perubahan struktur situs bisa memengaruhi cara program mencari elemen.
- Batasi data pada kebutuhan tugas dan tiga halaman katalog. Utamakan API resmi jika tersedia. Patuhi aturan situs, pembatasan akses, dan ketentuan berlangganan.
