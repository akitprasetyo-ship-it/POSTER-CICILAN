# Pembuat Poster Cicilan

Situs statis: satu file `index.html`. Tanpa build, tanpa backend, tanpa database.
Foto dan logo diproses langsung di browser, tidak diunggah ke server.

## Deploy
1. **GitHub:** buat repo baru, unggah `index.html` dan `README.md`.
2. **Vercel:** Add New → Project → pilih repo → Framework Preset **Other** → Deploy.

Setiap kali `index.html` diubah di GitHub, Vercel otomatis deploy ulang.

## Ubah isian awal
Di `index.html`, cari atribut `value=` pada kolom isian (nama produk, harga, DP, bunga, admin, tenor, toko, catatan) untuk mengganti nilai awalnya.
