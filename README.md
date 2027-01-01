# Website Template Umum

Repo profesional template website **umum** — 6 varian siap pakai, bukan terbatas satu niche. Semua varian: **subhalaman lengkap** (produk/layanan/artikel/kontak sesuai varian + privasi + syarat), karakter desain berbeda, **aksesibilitas** (skip-link, aria, fokus keyboard, kontras), form kontak + tombol WhatsApp, placeholder Analytics/GSC, OG image per varian, toggle **dark/white**, **ID/EN**, **SEO Google 4 pilar**, RSS, sitemap multi-URL, robots, 404 + contoh 301.

## 🎬 Demo

[![Demo video web-template — klik untuk menonton](demo-video/web-template-demo.gif)](https://rawcdn.githack.com/ricoreanz/web-template/fd20554aa91086decf52b5cfbabf6bc9bdf193a5/demo-video/index.html)

▶️ **[Tonton demo video (27 detik, vertikal)](https://rawcdn.githack.com/ricoreanz/web-template/fd20554aa91086decf52b5cfbabf6bc9bdf193a5/demo-video/index.html)** — tampilan website + 6 pilihan varian, dark/white, ID/EN, SEO 4 pilar. Klik GIF/tautan untuk membuka pemutar HTML5; video langsung diputar tanpa download.

Buka **[demo/index.html](demo/index.html)** — galeri varian, klik kartu untuk demo live tiap varian. Atau jalankan lokal:

```bash
python3 -m http.server 8000
# buka http://localhost:8000/demo/
```

## Varian

| Varian | Cocok untuk | Demo |
|---|---|---|
| 🚀 Landing Usaha | Untuk usaha & UMKM | [Demo](demo/) → `variants/landing-usaha/` |
| 🛍️ Toko / Produk | Untuk produk fisik & digital | [Demo](demo/) → `variants/toko-produk/` |
| 🛠️ Jasa | Untuk jasa & freelance | [Demo](demo/) → `variants/jasa/` |
| 📚 Blog / Tutorial | Untuk konten & edukasi | [Demo](demo/) → `variants/blog-tutorial/` |
| 🎯 Affiliate / Promo | Untuk promosi & affiliate | [Demo](demo/) → `variants/affiliate-promo/` |
| 🎨 Portofolio | Untuk kreator & profesional | [Demo](demo/) → `variants/portofolio/` |

Preview tiap varian (desktop + HP) ada di folder [`previews/`](previews/).

## Struktur

```
variants/   6 varian (index + subhalaman + privasi/syarat + feed/sitemap/robots)
sitemap.xml + robots.txt root (demo + semua varian)
demo/       galeri demo bisa diklik
demo-video/ pemutar HTML5 (index.html) + demo video vertikal (web-template-demo.mp4)
docs/       panduan pakai & kustomisasi
assets/     logo.svg + favicon.svg + og-<varian>.png (1200x630 per varian)
previews/   screenshot desktop/HP tiap varian
```

## Cara pakai

1. Pilih varian di `variants/`, salin foldernya.
2. Ganti `YourBrand`, `example.com`, `YOUR_CODE`, `YOUR_WHATSAPP_NUMBER`, kode GSC/GA4 di semua halaman varian.
3. Ganti `assets/logo.svg`, perbarui `feed.xml` + `sitemap.xml` dengan domain Anda.
4. Deploy ke hosting statis apa pun: Cloudflare Pages, Vercel, Netlify, GitHub Pages.

Detail: [docs/CARA-PAKAI.md](docs/CARA-PAKAI.md) · SEO: [docs/SEO-CHECKLIST.md](docs/SEO-CHECKLIST.md)

## SEO Google 4 pilar

1. **Teknis** — GSC, sitemap.xml, robots.txt, HTTPS, URL bersih, 404 + 301.
2. **On-Page** — keyword/long-tail, title 55–60, meta 150–160, satu H1, WebP+alt, internal linking, E-E-A-T.
3. **Performa** — mobile-first, LCP <2,5 dtk, INP, CLS, caching/CDN/minify.
4. **Off-Page/Schema** — JSON-LD LocalBusiness/Product/Article/Person/FAQ, backlink berkualitas anti-spam, Google Business Profile lokal.

Checklist lengkap: [docs/SEO-CHECKLIST.md](docs/SEO-CHECKLIST.md). Ranking tidak dijamin; ukur di Search Console.

## Repo

https://github.com/ricoreanz/web-template

## License

MIT License © 2027 YourBrand — bebas dipakai, diubah, dan dijual kembali dengan menyertakan lisensi ini. Lihat [LICENSE](LICENSE).

**Designed & Developed by [ricoreanz](https://github.com/ricoreanz)**

Template website umum profesional: 6 varian, dark/white, ID/EN, SEO 4 pilar.

## Performa terukur (lokal, 1 Jan 2027)

Index tiap varian 12–13,6 KB HTML (CSS inline, tanpa framework), respons lokal ±2–3 ms, gambar WebP lazy-load. Ukur ulang sesudah deploy dengan PageSpeed Insights untuk Core Web Vitals live (LCP/INP/CLS).

Karakter desain per varian: Landing hijau berani, Toko oranye katalog, Jasa serif editorial teal, Blog majalah ungu, Affiliate pink membulat CTA besar, Portofolio mono kotak amber. Header/logo besar proporsional di semua varian. Placeholder tersisa hanya yang wajib diganti pemakai: `YourBrand`, `example.com`, `YOUR_CODE`, `YOUR_WHATSAPP_NUMBER`, kode GSC/GA4.
