# Nuralam — Personal Knowledge Journal

Website personal untuk tulisan tentang AI, vibe coding, programming, software engineering, riset, dan eksperimen teknologi.

## 1. Repository GitHub

Buat repository dengan nama **`nuralam.github.io`** pada akun GitHub `nuralammm`.

## 2. Upload

Ekstrak ZIP ini, lalu upload seluruh isi folder ke root repository (bukan folder `nuralam-github-pages` itu sendiri).

Struktur root repository harus seperti ini:

```text
.
├── index.html
├── .nojekyll
├── README.md
├── assets/
│   ├── main.js
│   └── style.css
└── posts/
    ├── vibe-coding-bukan-sekadar-prompt.html
    ├── membangun-dengan-ai-tetap-butuh-fondasi.html
    ├── agentic-ai-dari-chatbot-ke-sistem-kerja.html
    └── catatan-seorang-builder.html
```

## 3. Aktifkan GitHub Pages

1. Buka repository `nuralam.github.io`.
2. Pilih **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`.
5. Klik **Save**.
6. Tunggu proses deployment, lalu buka https://nuralam.github.io/.

Dokumentasi: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## 4. Mengedit profil

Edit `index.html`, cari bagian `A LITTLE ABOUT ME`, lalu sesuaikan deskripsi agar benar-benar merepresentasikan profil Anda.

Periksa juga:
- Link GitHub `https://github.com/nuralam`
- Email `hello@nuralam.net` (ubah jika alamat ini bukan email publik yang ingin digunakan)
- Nama, tagline, dan kategori tulisan.

## 5. Menambahkan artikel

Cara paling sederhana untuk versi awal:
1. Duplikasi salah satu file di folder `posts/`.
2. Ubah judul, kategori, tanggal, estimasi waktu baca, dan isi artikel.
3. Simpan dengan nama file baru yang menggunakan huruf kecil dan tanda hubung.
4. Tambahkan kartu/link artikel tersebut di bagian `Latest writing` pada `index.html`.

## Catatan

- Website ini adalah static site: tidak ada backend, database, atau login.
- Jangan memasukkan password, API key, token, data mahasiswa, atau informasi privat ke repository.
- Semua konten website yang dipublikasikan dapat diakses publik.
- Artikel contoh adalah draft awal. Tinjau dan sesuaikan sudut pandang, pengalaman, serta fakta sebelum dipublikasikan.
- Font Inter dan DM Mono dimuat dari Google Fonts; jika tidak tersedia, browser menggunakan fallback.
