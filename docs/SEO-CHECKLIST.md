# SEO Google 4 Pilar — Checklist Template Website Umum

Ranking tidak dijamin siapa pun. Checklist ini menyiapkan fondasi yang benar:
mudah dirayapi, relevan, cepat di HP, dan terpercaya. Ukur hasilnya di
Google Search Console (klik, impresi, posisi), bukan dari tebakan.

## 1. SEO Teknis

- [ ] **Google Search Console**: daftarkan properti Domain, verifikasi via
  DNS TXT, pantau performa, kata kunci, dan error pengindeksan.
  Jangan hapus TXT verifikasi.
- [ ] **Sitemap XML**: tiap varian sudah punya `sitemap.xml`. Ganti
  `example.com` dengan domain Anda, submit URL sitemap di GSC.
- [ ] **robots.txt**: sudah `Allow: /` + `Disallow: /admin/ /login/ /cart/
  /checkout/` + baris `Sitemap:`. Sesuaikan path privat Anda.
- [ ] **HTTPS**: deploy hanya di hosting ber-SSL (Cloudflare Pages, Vercel,
  Netlify, GitHub Pages). Semua URL canonical/OG/sitemap memakai `https://`.
- [ ] **URL bersih**: singkat, deskriptif, mengandung kata kunci.
  Bagus: `/cara-optimasi-seo/` — Buruk: `/p=123?id=456`.
- [ ] **404 + 301**: tiap varian punya `404.html` (noindex, tautan beranda)
  dan `_redirects` contoh 301 halaman lama → halaman relevan
  (Netlify/Cloudflare Pages; di Vercel pakai `redirects` di `vercel.json`).
  Perbaiki broken link, jangan biarkan 404 menumpuk.
- [ ] **Canonical** per halaman sudah terpasang, ganti domainnya.

## 2. SEO On-Page

- [ ] **Riset kata kunci**: cari yang benar-benar dicari audiens, utamakan
  long-tail 3–5 kata (persaingan rendah, konversi tinggi). Satu halaman =
  satu maksud pencarian (search intent).
- [ ] **Title tag 55–60 karakter**, kata kunci utama di awal, menarik diklik.
  Template sudah dalam rentang ini — jaga saat mengganti brand.
- [ ] **Meta description 150–160 karakter**, ringkasan + ajakan bertindak.
- [ ] **Heading**: satu `<h1>` per halaman, sub-topik `<h2>`/`<h3>` berurutan.
- [ ] **Gambar**: format WebP terkompres (contoh `assets/og.webp`),
  `alt` deskriptif relevan, `width`/`height` terisi (anti-CLS),
  `loading="lazy"` untuk gambar di bawah lipatan.
- [ ] **Internal linking**: tiap varian punya blok "Jelajahi Halaman
  Terkait". Tautkan halaman relevan dengan teks tautan deskriptif.
- [ ] **E-E-A-T**: konten original, mendalam, akurat, menjawab intent.
  Tampilkan penulis/pengalaman nyata, sumber, tanggal update, kontak jelas.
  Jangan karang testimoni, angka, atau klaim.

## 3. Kecepatan & Core Web Vitals

- [ ] **Mobile-first**: Google menilai versi HP dulu. Template responsif,
  tombol/teks nyaman tanpa zoom — uji di HP asli.
- [ ] **LCP < 2,5 detik**: elemen utama cepat tampil; kompres gambar hero,
  jangan blokir render dengan script besar.
- [ ] **INP**: respons klik cepat; JavaScript seperlunya saja.
- [ ] **CLS**: tata letak stabil; selalu isi dimensi gambar/embed.
- [ ] **Caching + CDN + minify**: aktifkan cache browser & CDN
  (mis. Cloudflare), minifikasi CSS/JS saat deploy produksi.
- [ ] Ukur dengan PageSpeed Insights / Lighthouse sesudah deploy,
  perbaiki yang merah dulu, ukur ulang.

## 4. Off-Page & Schema

- [ ] **Schema JSON-LD** sudah terpasang per varian: LocalBusiness
  (landing/jasa), Product (toko), Article (blog), Person (portofolio),
  WebPage (affiliate), + FAQPage semua varian. Ganti nama, URL, harga,
  alamat, telepon placeholder dengan data asli — jangan data karangan.
  Validasi di Rich Results Test Google.
- [ ] **Backlink berkualitas**: dapatkan tautan alami dari situs relevan
  bereputasi (konten layak dikutip, guest blogging, publikasi media,
  direktori/komunitas niche). Hindari beli backlink spam/PBN.
- [ ] **Google Business Profile**: bila punya lokasi fisik/lokal, daftarkan
  dan lengkapi profil agar tampil di Maps & pencarian lokal; samakan
  nama-alamat-telepon (NAP) dengan website.
- [ ] Sebarkan tautan sah: profil sosial, channel, grup komunitas relevan,
  signature email — promosi jujur, bukan spam.

## Urutan kerja sesudah deploy

1. Ganti `YourBrand`, `example.com`, `YOUR_CODE`, data schema placeholder.
2. Deploy HTTPS, cek 404/redirect, sitemap & robots bisa dibuka.
3. Daftarkan GSC + submit sitemap, request indexing halaman utama.
4. PageSpeed Insights HP, perbaiki LCP/INP/CLS.
5. Pantau GSC mingguan: impresi, klik, kata kunci; perbaiki konten dari data.
