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

## Hosting ke Cloudflare

Ada dua jalur yang sama-sama bisa dipakai. Isi folder ini statis, jadi tidak ada
build step di keduanya. Repo ini sudah disiapkan untuk keduanya (ada `wrangler.toml`
**dan** tidak butuh framework).

### Opsi A — Cloudflare Pages (paling sederhana)

1. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** →
   **Connect to Git** → pilih repo `zeroclip-web`, branch `master`.
2. Framework preset: **None**, build command: **kosong**, output directory: **`/`**.
3. **Save and Deploy** → dapat domain `*.pages.dev`.

Alternatif tanpa Git: **Pages** → **Upload assets** → upload **isi** folder
`D:\zeroclipweb` (bukan folder induknya).

Batas Pages: **25 MiB per file**. Semua file di sini di bawah batas itu (video
terbesar ±18 MB), jadi aman.

### Opsi B — Workers dengan static assets (alur "Create a Worker")

Alur ini butuh `wrangler.toml`, dan file itu **sudah ada** di repo:

```toml
name = "zeroclip-web"
compatibility_date = "2026-01-01"

[assets]
directory = "./"
```

Artinya Worker ini tidak punya script; isinya hanya file statis. Langkah di
dashboard:

1. **Workers & Pages** → **Create** → **Connect to Git** → pilih `zeroclip-web`,
   branch `master`.
2. **Build command**: kosongkan.
3. **Deploy command**: `npx wrangler deploy`.
4. **Deploy** → dapat domain `*.workers.dev` (bisa diganti custom domain).

Catatan Opsi B:

- Tanpa `wrangler.toml`, alur Workers akan gagal dengan pesan
  "Missing entry-point to Worker script or to assets directory". Itu sebabnya file
  tersebut ada di repo.
- `package.json` hanya berisi `wrangler` sebagai devDependency dan script
  `deploy`/`dev`; tidak ada kode aplikasi di sini.
- `.assetsignore` mencegah `.git/`, `node_modules/`, `wrangler.toml`,
  `package.json`, `README-DEPLOY.md`, dan `.assetsignore` ikut ter-publish sebagai
  file website. **Penting:** wrangler tidak membaca `.gitignore`, jadi folder
  `node_modules` (dibuat otomatis oleh `bun install`/`npm install` di build
  Cloudflare) wajib ada di `.assetsignore`. Kalau tidak, deploy gagal dengan
  `Asset too large` karena `node_modules/workerd/bin/workerd` ±152 MiB.
- Sudah diuji lokal dengan `npx wrangler dev`: `/` → 200 (index.html),
  `/api/contoh.json` → 200, `/assets/hero-bg.png` → 200,
  `/preview/gaming-split.mp4` → 200, sedangkan `/.git/config` dan
  `/README-DEPLOY.md` → 404.

Jalur mana pun: **jangan** menaruh `_worker.js` atau `_routes.json` di folder ini.
Semua file di sini statis.

## Checkout lisensi (API Worker terpisah)

Form "Beli lisensi" di bagian `#harga` memanggil `POST /api/checkout` ke Worker
lisensi (`D:\zeroclip\zeroclip\license-server`), bukan ke situs statis ini.

- URL API diatur di skrip checkout dalam `index.html`:
  `var LICENSE_API = (window.ZC_LICENSE_API || 'https://zeroclip-license.workers.dev')...`
  Ganti `https://zeroclip-license.workers.dev` dengan URL Worker lisensi hasil
  `wrangler deploy`, atau set `window.ZC_LICENSE_API` sebelum skrip itu berjalan.
- Tambahkan origin website ini ke `ALLOWED_ORIGINS` di
  `license-server/wrangler.toml` (dipisahkan koma), misalnya
  `https://<nama>.workers.dev,https://<domain-kamu>`.
- Mode pembayaran diatur di Worker (`PAYMENT_PROVIDER` = `manual` | `tripay` |
  `mayar`). Untuk mode manual, isi `MANUAL_PAYMENT_INFO` di secret Worker agar
  instruksi transfer tampil di website.
- Saat `manual`, website menampilkan Order ID beserta instruksi; pembeli lalu
  mengaktifkan akun di aplikasi ZeroClip memakai email + Order ID + password.
  Untuk Tripay/Mayar, respons berisi `payment_url` dan website menampilkan tombol
  "Buka halaman pembayaran".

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
