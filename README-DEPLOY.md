# ZeroClip Website — Paket Siap Hosting

Folder ini adalah versi **website marketing ZeroClip** yang sudah digabung menjadi
satu file HTML (CSS + terjemahan EN/ID di dalamnya). Tidak ada workspace, tidak ada
engine, dan tidak ada kode Electron di sini.

## Isi folder

```
index.html                 Satu file: HTML + CSS + i18n (EN default, ID tersedia)
assets/                    Background hero, aurora, video demo, 4 font yang dipakai
preview/                   6 video contoh untuk carousel "Contoh hasil"
api/contoh.json            Daftar video contoh (pengganti /api/contoh milik app)
README-DEPLOY.md           File ini
```

Ukuran total: **±61,5 MB** (index.html ±200 KB, assets ±9,1 MB, preview ±52 MB).

## Lihat dulu di komputer

Cara paling gampang:

```powershell
cd "D:\zeroclipweb"
npx --yes serve . -l 8080
```

Lalu buka `http://localhost:8080`.

Kalau `index.html` diklik dua kali (file://), halaman tetap tampil, tetapi carousel
contoh tidak bisa memuat `api/contoh.json` karena browser memblokir fetch dari file
lokal. Untuk hasil penuh, pakai server HTTP di atas.

## Hosting ke Cloudflare Pages

1. Buka Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** →
   **Upload assets**.
2. Upload **isi** folder `D:\zeroclipweb` (bukan folder induknya).
3. Tidak perlu build command, tidak perlu framework. Output directory = `.`.
4. Setelah deploy, buka domain `*.pages.dev` yang diberikan.

Tidak perlu `_worker.js` dan tidak perlu `_routes.json`; semua file di sini statis.
Jangan menyalin `_worker.js` dari repo aplikasi ke folder ini.

Batas Cloudflare Pages: **25 MiB per file**. Semua file di folder ini di bawah batas
tersebut (video terbesar ±18 MB), jadi aman di-upload.

## Installer: sudah aktif di GitHub Releases

Dua tombol unduh di `index.html` mengarah ke:

```
https://github.com/Abimanyu-hash/zeroclip-download/releases/latest/download/ZeroClip-Setup-1.0.0.exe
```

Release `v1.0.0` sudah dibuat di repo publik `Abimanyu-hash/zeroclip-download`,
dan installer sudah diunggah sebagai asset. Sudah dicek: HTTP 200 dengan
`content-length` 207.333.748 byte.

Installer terbaru (13 Desember 2026):

```
Ukuran : 207.333.748 byte (197,7 MB)
SHA256 : C1EA57E39152540A22E21DA2C92430244C875D49F9E4133934824EBC9FC9DFC6
```

Kalau installer diperbarui nanti:

1. Buat release baru dengan tag lebih tinggi, unggah file dengan nama yang sama
   (`/releases/latest/...` otomatis menunjuk release terbaru).
2. Jangan menaruh `.exe` 207 MB di dalam commit repo: batas GitHub 100 MB/file.
   Selalu lewat Releases (batas 2 GB per asset).

Kalau URL installer berubah, ganti **dua** tempat di `index.html`:
`class="hero-dl"` (tombol hero) dan `class="dl-btn"` (tombol di bagian
"Unduh ZeroClip sekarang"). Jangan hanya salah satu.

Repo terkait:

- Aplikasi: `github.com/Abimanyu-hash/zeroclip` (private, kode lengkap)
- Website: `github.com/Abimanyu-hash/zeroclip-web` (public)
- Installer: `github.com/Abimanyu-hash/zeroclip-download` (public, Releases)

## Mengubah contoh video

Carousel membaca `api/contoh.json`. Isinya daftar nama file di folder `preview/`.

- Menambah contoh: taruh video di `preview/`, lalu tambahkan entrinya ke
  `api/contoh.json` (`name`, `size`, `mtime`, `dir`).
- Menghapus contoh: hapus file di `preview/` dan entrinya di JSON.
- Kalau tidak mau carousel sama sekali: kosongkan `files` menjadi `[]`
  (`{"files":[],"dir":"contoh"}`). Bagian contoh akan tampil kosong.

Nama file sengaja dibuat URL-safe (tanpa spasi/plus) supaya aman di Cloudflare.

## Bahasa

- Default: **English**.
- Tombol **ID** di kanan atas mengganti ke Bahasa Indonesia; pilihan disimpan di
  `localStorage` (`zc.lang`).
- Semua teks terjemahan ada di dalam `index.html` (cari `var EN = {`).

## Catatan

- File `D:\zero conver v2\zeroconvertmyid.html` **tidak diubah**. File itu hanya
  dibaca sebagai contoh format, lalu dibiarkan apa adanya.
- Website ini tidak memakai API, login, database, atau server. Semua statis.
- Installer tetap 100% lokal; website hanya tempat mengunduh.
