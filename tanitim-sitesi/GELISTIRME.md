# Treyler şablonu (Next.js + TypeScript)
Genel treyler üreticisi şablonu. Yeni müşteride kod değişmez: yalnızca `content/` (yazılar, ürünler, veriler), `public/` (görsel, model) ve marka renkleri (`app/globals.css` `:root`) değişir. Bu vaat `npm run brand-check` ile sınanır.
Komutlar: `npm run dev` (127.0.0.1:3000), `npm run build` (statik çıktı `out/`), `npm run typecheck`, `npm run test:e2e` (derler ve 53 testi koşar (axe erişilebilirlik dahil); var olan Chromium için `PW_CHROMIUM=/yol/chrome`, yoksa `npx playwright install chromium`), `npm run stills` (3D sahneden görseller), `npm run catalog` (PDF katalog, sonra tekrar build), `npm run brand-check`.
Notlar: iç sayfa stili `body:has([data-bc~="inner"])` (BodyClass bileşeninin HTML işareti, hidrasyon kayması olmasın), kaydırma girişi `.reveal` JS'siz (`animation-timeline: view()`), `scripts/serve-out.mjs` brotli ve önbellek başlığıyla canlıya yakın ölçüm sağlar.
Kurallar: "treyler" (dorse değil), tek CTA etiketi "Teklif Al", metinde em-dash yok, kaynak dil Türkçe, çeviri sözlüğü `content/i18n/en.ts` (anahtar Türkçe metin; metin değişince anahtar da güncellenir; eksik çeviriyi e2e testi yakalar), müşteri verisi (adres vb.) `translate="no"`.

## Yapı
- `content/`: tüm içerik (site.ts marka/ürünler, home.ts, pages.ts, b2b.ts, configurator.ts, gallery.ts, tour.ts, i18n/).
- `app/(tr)/` kökte Türkçe, `app/en/` İngilizce; iki ayrı kök yerleşim (`components/RootShell.tsx`, `<html lang>` sunucuda). Sayfa dosyaları ince: `components/pages/*Page.tsx` (lang parametreli) + `lib/meta.ts` metadata. `app/sitemap.ts` TR+EN hreflang.
- `components/`: React bileşenleri. `lib/`: `i18n.ts` (sunucuda çeviri), `drawing.ts` (ölçülü çizim), `lib/three/` (sahne, modeller, görüntüleyici; saf JS, yalnızca tarayıcıda yüklenir).
- `scripts/`: `serve-out.mjs` (out/ yerel sunucu), `render-stills.mjs`, `build-catalog.mjs`, `brand-swap-check.mjs`, `film-capture.mjs` (tanıtım filmi için gerçek siteyi kare kare çeker; sitede `?film` modu).
- `film/`: HyperFrames projesi (30 sn sessiz tanıtım filmi: SPEC.md, index.html, compositions/). Render: `cd film && npx hyperframes render`; web için küçültülmüş hali `public/video/` (ana sayfada `content/home.ts` VIDEO).

