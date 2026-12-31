# Dorse Sistemi

[English](README.en.md)

Dorse (treyler) üreticileri için üç parçalı bir çalışma: üretim takip uygulaması, tanıtım sitesi şablonu ve aynı üretim akışının Java ile yazılmış tasarım desenleri çalışması. Marka, kişi ve iletişim bilgileri kurgusaldır.

![Üretim panosu](web-mobil/docs/demo/screens/web-pano.webp)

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

## Görüntüler

![Tanıtım sitesi](tanitim-sitesi/docs/demo.gif)

- Takip uygulaması videoları: [web](web-mobil/docs/demo/web-demo.mp4) · [telefon](web-mobil/docs/demo/phone-demo.mp4)
- [Takip uygulaması ekranları](web-mobil/docs/demo/screens) · [Java ekranları](java/docs/ekranlar) · [UML şemaları](java/docs/uml/odev4)

## Geçmiş

Bu depo `dorse-takip`, `trailer-sitesi` ve `dorse-takip-java` depolarının birleşimidir. Üçünün commit geçmişi korunmuştur.
