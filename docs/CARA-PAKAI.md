# Cara Pakai — Website Template Umum

Template statis tanpa build step: HTML + CSS + JavaScript vanilla. Bisa dibuka langsung atau di-deploy ke hosting statis apa pun.

## 1. Pilih varian

| Varian | Folder | Subhalaman |
|---|---|---|
| Landing Usaha | `variants/landing-usaha/` | layanan, tentang, kontak, privasi, syarat |
| Toko / Produk | `variants/toko-produk/` | katalog, detail-produk, kontak, privasi, syarat |
| Jasa | `variants/jasa/` | layanan, proses, kontak, privasi, syarat |
| Blog / Tutorial | `variants/blog-tutorial/` | artikel, tutorial, tentang, privasi, syarat |
| Affiliate / Promo | `variants/affiliate-promo/` | produk, perbandingan, disclosure, privasi, syarat |
| Portofolio | `variants/portofolio/` | proyek, tentang, kontak, privasi, syarat |

Demo semua varian: buka `demo/index.html`, atau jalankan server lokal:

```bash
python3 -m http.server 8000
# buka http://localhost:8000/demo/
```

## 2. Ganti placeholder (wajib)

Cari-ganti di seluruh folder varian yang dipilih:

| Placeholder | Ganti dengan |
|---|---|
| `YourBrand` | Nama brand Anda |
| `example.com` | Domain Anda (tanpa `https://`) |
| `YOUR_CODE` | Kode CTA / affiliate / referral Anda |
| `YOUR_WHATSAPP_NUMBER` | Nomor WhatsApp format internasional, contoh `6281234567890` |
| `YOUR_GSC_VERIFICATION_CODE` | Kode verifikasi Google Search Console |
| `YOUR_GA4_MEASUREMENT_ID` | Measurement ID Google Analytics 4, format `G-XXXXXXXXXX` |
| `+62-812-0000-0000` | Nomor telepon bisnis di schema JSON-LD |
| `Kota Anda` | Kota bisnis di schema LocalBusiness |

Analytics dan GSC terpasang sebagai komentar HTML di `<head>` tiap halaman: isi kodenya, lalu hapus penanda komentar `<!--` dan `-->`.

## 3. Konten ID/EN

Teks dua bahasa ada di atribut `data-id` / `data-en` tiap elemen. Ubah keduanya agar toggle bahasa tetap konsisten. Subhalaman memakai bahasa Indonesia sebagai dasar; tambahkan atribut yang sama bila perlu versi Inggris penuh.

## 4. Warna & karakter desain

Tiap varian punya karakter sendiri lewat variabel CSS di `<style>`:

- `--accent` — warna aksen utama.
- `--radius` — kelengkungan kartu/tombol (toko tegas, affiliate membulat, portofolio kotak).
- `--font` — keluarga huruf (jasa/blog serif editorial, lainnya sans modern).
- `.hero` — rata tengah (landing/affiliate) atau rata kiri (toko/jasa/blog/portofolio).

Tema dark adalah bawaan; toggle matahari/bulan dan pilihan bahasa tersimpan di `localStorage` browser pengunjung.

## 5. Form kontak & WhatsApp

Halaman kontak berisi form (nama, email, pesan) dengan `action="https://example.com/kontak"`. Arahkan `action` ke layanan form Anda (Formspree, Getform, endpoint sendiri) atau ganti dengan tautan WhatsApp saja. Tombol WhatsApp melayang ada di semua halaman varian.

## 6. Gambar & OG

- `assets/logo.svg` dan `assets/favicon.svg` — ganti dengan logo Anda.
- `assets/og-<varian>.png` (1200x630) — gambar pratinjau sosial per varian, dirujuk `og:image` tiap halaman. Ganti file-nya, nama tetap, atau perbarui URL-nya.
- Gambar konten: pakai format WebP, isi `alt`, `width`/`height`, dan `loading="lazy"`.

## 7. SEO sebelum deploy

Ikuti [SEO-CHECKLIST.md](SEO-CHECKLIST.md): perbarui `sitemap.xml` + `feed.xml` dengan domain Anda, submit sitemap di Search Console, pastikan HTTPS aktif, dan sesuaikan schema JSON-LD dengan bisnis Anda. Halaman `privasi.html` dan `syarat.html` adalah draf umum — sesuaikan dengan kebijakan usaha Anda, bukan nasihat hukum.

## 8. Deploy

Salin folder varian terpilih (plus `assets/`) ke hosting statis: Cloudflare Pages, Vercel, Netlify, atau GitHub Pages. File `_redirects` berisi contoh redirect 301 untuk Netlify/Cloudflare Pages; sesuaikan dengan platform Anda.

## Aksesibilitas bawaan

Skip-link ke konten utama, `aria-label` navigasi/tombol, breadcrumb `aria-current`, label form terhubung, fokus keyboard terlihat (`:focus-visible`), kontras teks sekunder diperkuat, dan `prefers-reduced-motion` dihormati. Tetap uji dengan keyboard (Tab) dan pembaca layar sebelum rilis.
