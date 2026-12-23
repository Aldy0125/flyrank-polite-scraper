# The Polite Scraper

Program Python ini mengambil, membersihkan, dan memeriksa data buku dari [Books to Scrape](https://books.toscrape.com/), situs latihan pengambilan data web.

## Cakupan

Program membaca tiga halaman pertama katalog dan 60 halaman rincian buku. Data yang dicatat meliputi judul, alamat produk, harga, ketersediaan, penilaian, deskripsi, halaman sumber, dan waktu pengambilan.

## Batas penggunaan

Pada 18 Oktober 2026, permintaan ke [robots.txt](https://books.toscrape.com/robots.txt) menghasilkan `HTTP 404 Not Found`. Ketiadaan berkas ini tidak memberi izin untuk mengirim permintaan tanpa batas.

Program memperkenalkan identitasnya, membatasi waktu tunggu, memeriksa status HTTP, memberi jeda antarpermintaan, dan menyimpan salinan halaman untuk mengurangi permintaan berulang. Sebelum memakai program di situs lain, saya akan memeriksa aturan dan ketentuan situs tersebut.
