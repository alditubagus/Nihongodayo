# Nihongodayo — Persiapan JLPT N2

Aplikasi web (PWA) untuk menghafal kotoba JLPT N2: mode hafalan, kuis pilihan ganda, daftar kata, dan progres. Tampilan gelap.

## Struktur

- `index.html` — aplikasi (HTML, CSS, JS dalam satu file)
- `data/kotoba.json` — data kata per hari
- `sw.js` — service worker (bisa dipakai offline)
- `manifest.json`, `icon.svg` — agar bisa di-install di HP

## Format data `data/kotoba.json`

```json
{
  "sets": [{ "set": 1, "total": 1000 }],
  "days": [
    {
      "day": 1,
      "set": 1,
      "words": [
        { "kanji": "穴", "kana": "あな", "arti": "lubang" }
      ]
    }
  ]
}
```

- Setiap hari berisi 30 kata. Hari terakhir tiap set bisa berisi kurang dari 30.
- Pengecoh untuk soal dibuat otomatis dari kata lain dengan panjang yang mirip.
- Semua hari selalu bisa dibuka, termasuk hari yang sudah pernah dipelajari.

## Publikasi ke GitHub Pages

1. Jalankan di folder proyek:
   ```bash
   git init
   git add .
   git commit -m "Versi awal Nihongodayo"
   git branch -M main
   git remote add origin https://github.com/alditubagus/Nihongodayo.git
   git push -u origin main
   ```
   Jika repo sudah berisi file, lakukan `git pull origin main --rebase` sebelum `push`.
2. Di GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
3. Aplikasi terbuka di `https://alditubagus.github.io/Nihongodayo/`.

## Install di HP

- **Android (Chrome):** buka link → menu ⋮ → *Install app* / *Tambahkan ke layar utama*.
- **iPhone (Safari):** buka link → tombol Share → *Add to Home Screen*.

## Update materi atau fitur

Edit file, lalu:
```bash
git add .
git commit -m "Tambah kotoba hari 2"
git push
```
Buka ulang aplikasi; data terbaru akan muncul saat online.

## Aturan membuka hari

- Hari 1 selalu terbuka.
- Hari berikutnya terbuka setelah kuis hari sebelumnya selesai.
- Hari yang sudah selesai bisa dibuka lagi kapan saja untuk latihan ulang.
- Untuk membuka semua hari saat testing, ubah `isOpen` di `index.html` menjadi `const isOpen = () => true;`.
