# Portofolio — Muhammad Farhan

Website portofolio satu halaman untuk **Muhammad Farhan** (Lulusan Teknik Mesin UNS) dengan konsep desain **Lembar Gambar Teknik Kapal**. Dibangun dengan HTML, CSS, dan JavaScript murni tanpa framework atau build step.

## Struktur File

```text
.
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── assets/
│   ├── CV-Muhammad-Farhan.pdf            (tambahkan file PDF)
│   ├── Portofolio-Muhammad-Farhan.pdf    (tambahkan file PDF)
│   └── img/                              (tambahkan foto & render)
└── README.md
```

## Cara Deploy

### 1. GitHub Pages
1. Buat repository baru di GitHub, lalu unggah seluruh isi folder ini ke branch `main`.
2. Buka **Settings → Pages**.
3. Pada bagian **Build and deployment**, pilih **Source: Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Simpan. Situs akan aktif di `https://<username>.github.io/<nama-repo>/` dalam beberapa menit.

### 2. Netlify
1. Buka [Netlify](https://app.netlify.com/) dan pilih **Add new site → Deploy manually** (atau hubungkan ke repository GitHub).
2. Jika manual, seret (drag & drop) folder proyek ini ke area upload Netlify.
3. Tidak perlu build command atau publish directory khusus karena `index.html` berada di root.

## Daftar Aset yang Perlu Diisi

Sebelum file gambar dimasukkan, situs otomatis menampilkan kotak placeholder bergaya gambar teknik beserta nama file. Masukkan file berikut ke folder yang sesuai (disarankan format WebP/JPG/PNG yang sudah dikompres):

### Dokumen PDF (`assets/`)
- `assets/CV-Muhammad-Farhan.pdf`
- `assets/Portofolio-Muhammad-Farhan.pdf`

### Foto & Render (`assets/img/`)
- **Hero & Profil:** `wisuda-toga.jpg`
- **Sheet 01 (Mesin Pencacah PET):** `shredder-render-motor.jpg`, `shredder-assembly-drawing.png`, `shredder-detail-3d.png`, `ansys-ui-result.png`, `ansys-deformasi.png`, `diagram-pisau.png`
- **Sheet 02 (Speedboat 38 Feet):** `speedboat-render-exterior.png`, `speedboat-interior-1.png`, `speedboat-interior-2.png`, `speedboat-interior-3.png`, `sertifikat-buku.png`
- **Sheet 03 (PPNS Maritime 5.0):** `ppns-render-kapal.png`, `ppns-tim-juara.jpg`
- **Sheet 04 (KKI 2024):** `kki2024-render.png`, `kki2024-tim.jpg`
- **Sheet 05 (KKI 2025):** `kki2025-render.png`
- **Sheet 06 (Greenhouse Melon KKN):** `kkn-alat-1.jpg`, `kkn-alat-2.jpg`, `kkn-alat-3.jpg`, `kkn-kolase-lapangan.jpg`
