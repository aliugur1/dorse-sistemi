# Dorse Sistemi (Trailer System)

[Türkçe](README.md)

A three-part project for semi-trailer manufacturers ("dorse" is Turkish for semi-trailer): a production tracking app, a marketing site template, and a design patterns study of the same production flow in Java. Brands, people and contact details are fictional.

[![Dorse Sistemi promo video](docs/tanitim.gif)](docs/dorse-tanitim.mp4)

Click the image for the full video: [dorse-tanitim.mp4](docs/dorse-tanitim.mp4) (42 seconds, Turkish captions).

## Parts

| Folder | What it does | Stack |
|---|---|---|
| [`web-mobil/`](web-mobil) | The owner opens orders on a web board, workshop staff run station jobs from their phones, and customers check the stage with a tracking code | Next.js, Expo (React Native), Supabase (PostgreSQL), TypeScript |
| [`tanitim-sitesi/`](tanitim-sitesi) | A fully static Turkish and English marketing site template with 3D scenes for a trailer manufacturer | Next.js, Three.js, GSAP, TypeScript |
| [`java/`](java) | Coursework that builds the same production flow with the State, Builder and Bridge patterns, documented in UML | Java 17, Swing, Maven, JUnit |

## How the parts relate

- The production flow is shared: press and laser, welding, sandblasting, painting, assembly, final inspection and delivery. When a defect is found, the trailer goes back to the relevant station.
- The Java study came first. The transition rules in `web-mobil/packages/kurallar` are based on its behaviour, and the differences are listed in the [design document](web-mobil/docs/specs/2026-12-08-dorse-takip.md) (Turkish).
- `java/` exists to demonstrate design patterns. It keeps its data in memory and is not the backend of the web app.
- Each part is installed and run on its own. The marketing site and the tracking app are not linked yet.

## Running

Start each group of commands from the repository root. The README in each folder is in Turkish.

**Web and mobile** (needs Node.js 26 and Docker, details in the [README](web-mobil/README.md))

```sh
cd web-mobil
npm ci
npx supabase start
npm run web:setup
npm run dev
```

**Marketing site** ([README](tanitim-sitesi/README.md))

```sh
cd tanitim-sitesi
npm install
npm run dev
```

**Java** (needs JDK 17, [README](java/README.md))

```sh
cd java
./mvnw -B verify
java -cp target/classes dorse.Uygulama
```

## Screenshots

Brands, people and data in the images are samples.

### Marketing site

| | |
| --- | --- |
| **Home**<br>![Home](docs/ekran/site-ana.webp) | **Products**<br>![Products](docs/ekran/site-urunler.webp) |
| **Product page**<br>![Product page](docs/ekran/site-urun.webp) | **Gallery**<br>![Gallery](docs/ekran/site-galeri.webp) |

### Production tracking, web

| | |
| --- | --- |
| **Production board**<br>![Production board](web-mobil/docs/demo/screens/web-pano.webp) | **New order**<br>![New order](web-mobil/docs/demo/screens/web-yeni-siparis.webp) |
| **Order detail and delays**<br>![Order detail and delays](web-mobil/docs/demo/screens/web-detay-gecikme.webp) | **Customer tracking**<br>![Customer tracking](web-mobil/docs/demo/screens/web-musteri-takip.webp) |

### Production tracking, phone

<p>
  <img src="web-mobil/docs/demo/screens/mobil-is-listesi.webp" width="220" alt="Job list">
  <img src="web-mobil/docs/demo/screens/mobil-is-suruyor.webp" width="220" alt="Job in progress">
  <img src="web-mobil/docs/demo/screens/mobil-kontrol-listesi.webp" width="220" alt="Inspection result">
  <img src="web-mobil/docs/demo/screens/mobil-hata-aciklamasi.webp" width="220" alt="Defect note">
</p>

### Java

| | |
| --- | --- |
| **Owner screen**<br>![Owner screen](java/docs/ekranlar/g08_dorseler.png) | **Customer tracking**<br>![Customer tracking](java/docs/ekranlar/g11_musteri_takip.png) |

Recordings: [web demo](web-mobil/docs/demo/web-demo.mp4) · [phone demo](web-mobil/docs/demo/phone-demo.mp4) · [UML diagrams](java/docs/uml/odev4)

## History

This repository combines `dorse-takip`, `trailer-sitesi` and `dorse-takip-java`. The commit history of all three is preserved.
