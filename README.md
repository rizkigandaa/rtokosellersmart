# TokoKu Seller Hub (prototipe statis)

Dashboard penjual marketplace berbahasa Indonesia. Satu berkas `index.html`, tanpa build, tanpa backend.

## Akun demo
- Akun: `penjual@tokoku.id`
- Sandi: `tokoku123`
- Kode OTP: `123456`

## Deploy ke Vercel
**Lewat dashboard**
1. Ekstrak zip ini, unggah foldernya ke repo GitHub.
2. Di vercel.com pilih Add New > Project, impor repo tersebut.
3. Framework Preset: Other. Kosongkan Build Command dan Output Directory, lalu Deploy.

**Lewat CLI**
```
npm i -g vercel
cd tokoku-seller-hub
vercel --prod
```

## Jalankan lokal
```
npx serve .
```

## Catatan
Data (pesanan, produk, saldo) hanyalah contoh di memori dan kembali ke awal saat halaman dimuat ulang. Hanya tema dan status login yang disimpan di localStorage.

## Fitur tambahan (versi 1.1)
- Hak akses per peran (Pemilik, Admin, Staf gudang, Staf CS): ganti peran dari menu profil untuk mencoba. Menu yang tidak diizinkan disembunyikan.
- Edit massal harga (%) dan stok produk lewat kotak centang.
- Ekspor produk ke CSV, impor CSV dengan validasi, dan templat CSV.
- Cetak label pengiriman (satuan dan massal) dan laporan penghasilan lewat dialog cetak browser (bisa disimpan sebagai PDF).
- Unduh laporan penghasilan sebagai CSV (terbuka di Excel).
- Formulir daftar penjual baru dan lupa sandi dengan validasi.

## Etalase pembeli (versi 1.2)
- Buka `toko.html` (di Vercel: `/toko`) untuk melihat produk, mencari, memfilter kategori, memasukkan ke keranjang, checkout, dan melacak pesanan.
- Produk yang tampil adalah produk aktif dari dashboard penjual. Pesanan pembeli masuk ke menu Pesanan penjual dan stok berkurang.
- Data dibagi lewat localStorage, jadi hanya bekerja di satu browser pada satu perangkat (demo). Agar pembeli di perangkat lain bisa memesan, backend dan database diperlukan.
