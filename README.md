# Dorse Sistemi

[English](README.en.md)

Dorse (treyler) üreticileri için üç parçalı bir çalışma: üretim takip uygulaması, tanıtım sitesi şablonu ve aynı üretim akışının Java ile yazılmış tasarım desenleri çalışması. Marka, kişi ve iletişim bilgileri kurgusaldır.

[![Dorse Sistemi tanıtım videosu](docs/tanitim.gif)](docs/dorse-tanitim.mp4)

Tam videoyu izlemek için görsele tıkla: [dorse-tanitim.mp4](docs/dorse-tanitim.mp4) (42 saniye).

## Parçalar

| Klasör | Ne yapar | Teknoloji |
|---|---|---|
| [`web-mobil/`](web-mobil) | Patron web panosundan sipariş açar, atölye personeli telefondan istasyon işlerini yürütür, müşteri takip koduyla aşamayı görür | Next.js, Expo (React Native), Supabase (PostgreSQL), TypeScript |
| [`tanitim-sitesi/`](tanitim-sitesi) | Treyler üreticisi için 3D sahneli, Türkçe ve İngilizce, tamamen statik tanıtım sitesi şablonu | Next.js, Three.js, GSAP, TypeScript |
| [`java/`](java) | Aynı üretim akışını State, Builder ve Bridge desenleriyle kuran, UML şemalı ders çalışması | Java 17, Swing, Maven, JUnit |

## Parçaların ilişkisi

- Üretim akışı ortaktır: Pres-Lazer, Kaynak, Kumlama, Boya, Montaj, Son Kontrol ve teslim. Hata bulunursa dorse ilgili istasyona geri döner.
- Java çalışması önce yazıldı. `web-mobil/packages/kurallar` içindeki geçiş kuralları onun davranışını temel alır, farklar [tasarım dokümanında](web-mobil/docs/specs/2026-12-08-dorse-takip.md) yazılıdır.
- `java/` tasarım desenlerini göstermek için yapılmış bir çalışmadır. Verileri bellekte tutar ve web uygulamasının sunucusu değildir.
- Üç parça birbirinden bağımsız kurulur ve çalışır. Tanıtım sitesi ile takip uygulaması arasında henüz bağlantı yoktur.

## Çalıştırma

Her komut grubunu depo kökünden başlatın.

**Web ve mobil** (Node.js 26 ve Docker gerekir, ayrıntılar [README](web-mobil/README.md) içinde)

```sh
cd web-mobil
npm ci
npx supabase start
npm run web:setup
npm run dev
```

**Tanıtım sitesi** ([README](tanitim-sitesi/README.md))

```sh
cd tanitim-sitesi
npm install
npm run dev
```

**Java** (JDK 17 gerekir, [README](java/README.md))

```sh
cd java
./mvnw -B verify
java -cp target/classes dorse.Uygulama
```

## Ekran görüntüleri

Görüntülerdeki marka, kişi ve veriler örnektir.

### Tanıtım sitesi

| | |
| --- | --- |
| **Ana sayfa**<br>![Ana sayfa](docs/ekran/site-ana.webp) | **Ürünler**<br>![Ürünler](docs/ekran/site-urunler.webp) |
| **Ürün detayı**<br>![Ürün detayı](docs/ekran/site-urun.webp) | **Galeri**<br>![Galeri](docs/ekran/site-galeri.webp) |

### Üretim takibi, web

| | |
| --- | --- |
| **Üretim panosu**<br>![Üretim panosu](web-mobil/docs/demo/screens/web-pano.webp) | **Yeni sipariş**<br>![Yeni sipariş](web-mobil/docs/demo/screens/web-yeni-siparis.webp) |
| **Gecikme ve detay**<br>![Gecikme ve detay](web-mobil/docs/demo/screens/web-detay-gecikme.webp) | **Müşteri takibi**<br>![Müşteri takibi](web-mobil/docs/demo/screens/web-musteri-takip.webp) |

### Üretim takibi, telefon

<p>
  <img src="web-mobil/docs/demo/screens/mobil-is-listesi.webp" width="220" alt="İş listesi">
  <img src="web-mobil/docs/demo/screens/mobil-is-suruyor.webp" width="220" alt="Süren iş">
  <img src="web-mobil/docs/demo/screens/mobil-kontrol-listesi.webp" width="220" alt="Kontrol sonucu">
  <img src="web-mobil/docs/demo/screens/mobil-hata-aciklamasi.webp" width="220" alt="Hata açıklaması">
</p>

### Java

| | |
| --- | --- |
| **Patron ekranı**<br>![Patron ekranı](java/docs/ekranlar/g08_dorseler.png) | **Müşteri takibi**<br>![Müşteri takibi](java/docs/ekranlar/g11_musteri_takip.png) |

Kayıtlar: [web demosu](web-mobil/docs/demo/web-demo.mp4) · [telefon demosu](web-mobil/docs/demo/phone-demo.mp4) · [UML şemaları](java/docs/uml/odev4)

## Geçmiş

Bu depo `dorse-takip`, `trailer-sitesi` ve `dorse-takip-java` depolarının birleşimidir. Üçünün commit geçmişi korunmuştur.
