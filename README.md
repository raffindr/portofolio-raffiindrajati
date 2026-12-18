# Portfolio – Raffi Indrajati

Static portfolio website (HTML + CSS + JS in one file). No build step.

## Struktur

```
portfolio-raffi/
├── index.html
├── README.md
└── assets/
    ├── foto.jpg                 # foto profil (opsional)
    ├── cert-juara-kimnas.jpg
    ├── cert-pertamina.jpg
    ├── cert-lab-assistant.jpg
    ├── cert-ketua-hmtm.jpg
    └── cert-bem-sosmas.jpg
```

Jika gambar belum ada, halaman tetap tampil normal (gambar disembunyikan otomatis).

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub, misalnya `portfolio` (atau `raffiindrajati.github.io` untuk URL utama).
2. Upload semua file di folder ini ke repository.
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Situs aktif di `https://<username>.github.io/<nama-repo>/`.

Atau lewat terminal:

```bash
git init
git add .
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/<username>/<nama-repo>.git
git push -u origin main
```

## Mengubah konten

Semua teks ada di `index.html`, dibagi per section: `#introduction`, `#experience`, `#leadership`, `#projects`, `#rewards`. Warna utama diatur di `:root` pada bagian `<style>` (`--amber`).
