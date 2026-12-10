# Etalase Exceed Express

Etalase online toko-toko mitra Exceed Express (Jayapura). Pembeli memilih toko,
memesan lewat etalase, pesanan masuk ke WhatsApp admin Exceed, lalu kurir
menjemput dari toko dan mengantar ke pembeli. **Antar Tuntas, Harga Pas.**

Satu halaman statis (HTML/CSS/JS) — jalan di HP dan laptop, bisa dipasang
sebagai aplikasi (PWA), dan di-hosting gratis di GitHub Pages.

## Link yang bisa dibagikan

Etalase memakai *hash routing*, jadi setiap toko dan produk punya link sendiri:

- Beranda etalase: `https://<akun>.github.io/toko-exceed/#/`
- Link toko: `https://<akun>.github.io/toko-exceed/#/toko/<slug-toko>`
- Link produk: `https://<akun>.github.io/toko-exceed/#/produk/<id-produk>`

Di halaman toko dan produk ada tombol **Salin Tautan** dan **Bagikan via
WhatsApp**. Mitra bisa menyebar link tokonya sendiri ke pelanggan.

Catatan jujur: pratinjau tautan (gambar/judul saat link ditempel di chat)
menampilkan identitas etalase secara umum, bukan per produk — pratinjau per
produk butuh server, sedangkan etalase ini statis tanpa biaya server.

## Mengelola toko & produk (admin)

Semua data ada di **`toko.json`** — satu berkas. Setelah mengubahnya, halaman
otomatis memakai data baru (salinan cadangan di dalam `index.html` hanya
dipakai bila `toko.json` gagal dimuat; perbarui juga bila perlu).

### Menambah toko mitra

Tambahkan satu objek ke daftar `toko`:

```json
{
  "slug": "nama-toko-tanpa-spasi",
  "nama": "Nama Toko Asli",
  "kategori": "Kosmetik",
  "areaJemput": "Abepura / Kotaraja",
  "rating": 5.0,
  "deskripsi": "Deskripsi singkat toko.",
  "waAdmin": "",
  "produk": [ ... ]
}
```

`slug` menjadi bagian link toko — pakai huruf kecil dan tanda hubung, jangan
diubah setelah link disebar.

### Menambah produk

Di dalam `produk` toko tersebut:

```json
{
  "id": "unik01",
  "nama": "Nama Produk",
  "harga": 45000,
  "hargaCoret": 59000,
  "stok": 20,
  "rating": 4.8,
  "terjual": 0,
  "foto": "https://…/foto-produk.jpg",
  "deskripsi": "Deskripsi produk."
}
```

- `id` harus unik di seluruh etalase (menjadi link produk).
- `hargaCoret` boleh `0` bila tidak ada harga coret.
- `foto` boleh dikosongkan — tampil placeholder. Gunakan tautan foto
  `https://` atau berkas foto di repo ini.
- Toko/produk bawaan berlabel **(Contoh)** — ganti atau hapus sebelum etalase
  disebar ke pelanggan.

### Mengubah biaya layanan & ongkir

- Biaya layanan per pesanan: `config.biayaLayanan` di `toko.json`
  (bawaan Rp1.500). Tampil transparan di rincian sebelum pembeli memesan.
- Ongkir per area: daftar `area` di `toko.json`
  (Kodya/Entrop Rp10.000, Abepura/Kotaraja Rp13.000, Waena Rp15.000,
  Sentani Kota Rp20.000).
- Nomor WhatsApp admin penerima pesanan: `config.whatsappAdmin`
  (format internasional tanpa `+`, mis. `628215006669`).

## Alur pesanan

1. Pembeli membuka link toko/produk, memasukkan produk ke keranjang
   (keranjang terpisah per toko, checkout per toko).
2. Pembeli mengisi nama, HP/WA, alamat, area, dan pembayaran
   (COD/Transfer). Rincian: subtotal + ongkir area + biaya layanan.
3. Tombol **Pesan via WhatsApp** membuka WhatsApp admin dengan teks pesanan
   lengkap (nomor pesanan, toko, rincian, total, data pembeli).
4. Admin meneruskan pesanan ke toko mitra dan menjadwalkan jemput kurir
   sesuai alur operasional Exceed (jemput 09.00–11.30, antar mulai 13.00).

## Batasan (jujur)

- Tanpa backend/database: **harga dan stok final dikonfirmasi admin via
  WhatsApp sebelum pengantaran.** Stok di etalase adalah acuan, bukan
  pengunci stok otomatis.
- Pembayaran transfer: instruksi rekening diberikan admin via WhatsApp
  setelah pesanan dikonfirmasi (tidak ada nomor rekening tertanam di situs).
- Keranjang tersimpan di perangkat pembeli (localStorage).
- Harga dihitung ulang dari `toko.json` saat checkout; mengubah tampilan di
  browser tidak mengubah total pesanan yang terkirim — admin tetap
  memverifikasi total final.

## Deploy (GitHub Pages, gratis)

1. Buat repo publik `toko-exceed` di akun GitHub Exceed.
2. Unggah semua berkas folder ini (`index.html`, `toko.json`, `logo.jpg`,
   `icon.svg`, `manifest.webmanifest`, `sw.js`, `README.md`).
3. Aktifkan Pages: Settings → Pages → Branch `main`, folder `/ (root)`.
4. Etalase live di `https://<akun>.github.io/toko-exceed/`.

## Berkas

- `index.html` — seluruh etalase (tampilan + logika).
- `toko.json` — data toko, produk, area ongkir, dan konfigurasi.
- `logo.jpg` — logo asli Exceed Express.
- `icon.svg`, `manifest.webmanifest`, `sw.js` — PWA (bisa dipasang di HP,
  tetap terbuka saat koneksi putus).
