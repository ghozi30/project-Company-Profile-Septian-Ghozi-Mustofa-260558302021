# STILVA — Everyday Apparel (Est. 2030)

Website *Company Profile* bergaya editorial modern untuk **STILVA** (*"Gaya Sempurna, Harga Logis"*), merek ritel fesyen yang menghubungkan kualitas pabrik tangan pertama langsung ke lemari pakaian pelanggan dengan harga yang jujur dan ukuran inklusif.

---

## Deskripsi Singkat Project

Website statis ini dirancang dengan pendekatan editorial kontemporer menggunakan palet warna hangat (`#FAF8F5`, `#F4F1EA`), aksen perunggu (`#B68A56`), serta kontras gelap (`#141413`). Seluruh pengalaman pengguna dilengkapi animasi halus, navigasi antar bagian yang presisi, serta katalog interaktif yang responsif untuk perangkat desktop, tablet, dan mobile.

### Fitur Utama
- **Fullscreen Preloader Curtain & Magnetic Cursor**: Animasi pembuka dengan progress bar dan kursor interaktif di desktop.
- **Identitas & Filosofi Perusahaan (01)**: Manifesto merek, visi-misi, serta 4 metrik statistik dengan animasi *count-up*.
- **Empat Pilar Keunggulan (02)**: Penjabaran nilai jual utama STILVA (*Harga Jujur, 3-Stage QC, Inclusive Sizing, 100% Real Picture*).
- **Archive Lookbook & Horizontal Runway (03)**: Katalog produk interaktif dengan filter kategori (*Daily Essentials, Smart Casual, Accessories*), tampilan responsif (1 kartu penuh di HP, 2 kartu di Tablet, runway horizontal di Desktop), serta **Modal Detail & Size Chart (S–XXL)** yang terhubung langsung ke WhatsApp.
- **Alur Kurasi & Quality Control (04)**: Seksi gelap berkonsep *sticky sidebar* dengan 4 tahapan timeline protokol kurasi.
- **Testimoni Pelanggan (05)** & **WhatsApp Concierge Form (06)**: Ulasan terverifikasi dan formulir konsultasi/pemesanan yang otomatis memformat pesan ke WhatsApp resmi STILVA.

---

## Teknologi yang Digunakan

- **Markup & Styling**: HTML5, CSS3, [Tailwind CSS (CDN)](https://tailwindcss.com/)
- **Interaktivitas & Animasi**: JavaScript (ES6+), [GSAP & ScrollTrigger (CDN)](https://gsap.com/)
- **Ikon & Tipografi**: [Lucide Icons (CDN)](https://lucide.dev/), Google Fonts (`Cormorant Garamond`, `Plus Jakarta Sans`, `JetBrains Mono`)
- **Aset Vektor**: SVG 4K (*Cubic Bézier*) untuk monogram **SV** dan *brand lockup* **STILVA**

---

## Struktur Folder

Struktur direktori proyek disusun mengikuti standar web statis global:

```text
.
├── index.html                  # Halaman utama company profile STILVA
├── README.md                   # Dokumentasi proyek
└── assets/
    ├── css/
    │   └── style.css           # Stylesheet kustom, grid arsitektural, animasi & cursor
    ├── js/
    │   └── app.js              # Logika GSAP, filter lookbook, modal size chart & form WA
    └── images/
        ├── logo.svg            # Brand lockup lengkap STILVA (vektor SVG)
        └── logo-icon.svg       # Ikon monogram SV (vektor SVG & favicon)
```

---

## Langkah Menjalankan

Karena proyek ini dibangun tanpa *build tools* (murni HTML, CSS, dan JavaScript statis), Anda dapat menjalankannya dengan salah satu cara berikut:

### 1. Buka Langsung di Browser
1. Unduh atau *clone* repositori ini:
   ```bash
   git clone https://github.com/ghozi30/project-Company-Profile-SeptianGhoziMustofa-260558302021.git
   ```
2. Masuk ke folder proyek dan klik dua kali file `index.html` untuk membukanya di browser (Chrome, Edge, Firefox, atau Safari).

### 2. Menggunakan Live Server (Direkomendasikan untuk Development)
1. Buka folder proyek di **VS Code**.
2. Pasang ekstensi **Live Server** (oleh Ritwick Dey).
3. Klik kanan pada `index.html` lalu pilih **Open with Live Server**, atau jalankan server lokal lewat terminal:
   ```bash
   npx serve .
   ```
4. Akses alamat lokal yang muncul di terminal (misalnya `http://localhost:3000`).
