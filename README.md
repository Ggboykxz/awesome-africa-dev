# awesome-africa-dev

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&color=%231D9E75)](http://makeapullrequest.com)
[![Contributors](https://img.shields.io/github/contributors/africa-dev/awesome-africa-dev?style=flat-square&color=%231D9E75)](https://github.com/africa-dev/awesome-africa-dev/graphs/contributors)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&color=%231D9E75)](https://opensource.org/licenses/MIT)

> **EN**: The ultimate resource list for developers building apps for the African market 🌍
>
> **FR**: La liste ultime des ressources pour les développeurs qui construisent des applications pour le marché africain 🌍

Une collection curée des meilleures APIs, SDKs, outils et tutoriels pour créer des applications mobiles et web adaptées au marché africain subsaharien et francophone.

---

## Table des Matières / Table of Contents

- [Paiement Mobile](#paiement-mobile)
- [APIs Africaines par Catégorie](#apis-africaines-par-catégorie)
- [Localisation](#localisation)
- [Optimisation Low-Bandwidth](#optimisation-low-bandwidth)
- [Templates Starter](#templates-starter)
- [Build Your Own](#build-your-own)
- [Maps & Géolocalisation](#maps--géolocalisation)
- [Communauté & Ressources](#communauté--ressources)
- [Contributing](#contributing)

---

## Paiement Mobile / Mobile Payments

> **EN**: This section lists mobile money and payment APIs available across African countries.
> **FR**: Cette section liste les APIs de paiement mobile disponibles à travers les pays africains.

| Service | Pays | API | SDK Flutter | SDK React/JS | Docs | USSD | Status |
|---------|------|-----|------------|--------------|------|------|--------|
| [MoovMoney](docs/payment-integration/moovmoney.md) | Gabon, Togo, Benin, Côte d'Ivoire | REST OAuth2 | ✅ | ✅ | [Link](https://developer.moov.com) | ✅ | ✅ Active |
| [Airtel Money](docs/payment-integration/airtel-money.md) | Congo, Zambia, Kenya, Uganda | REST | ✅ | ✅ | [Link](https://airtel.com/money) | ✅ | ✅ Active |
| [MTN Mobile Money](docs/payment-integration/mtn-momo.md) | Ghana, Uganda, Cameroon | REST | ✅ | ✅ | [Link](https://mtn.com) | ✅ | ✅ Active |
| [Orange Money](docs/payment-integration/orange-money.md) | Senegal, Mali, Côte d'Ivoire | REST | ✅ | ✅ | [Link](https://orange.com) | ✅ | ✅ Active |
| [Wave](docs/payment-integration/wave.md) | Senegal, Côte d'Ivoire, Burkina Faso | REST API | ✅ | ✅ | [Link](https://wave.com) | ❌ | ✅ Active |
| [CinetPay](docs/payment-integration/cinetpay.md) | 17 pays Africa | REST | ✅ | ✅ | [Link](https://cinetpay.com) | ✅ | ✅ Active |
| [Flutterwave](https://flutterwave.com) | Nigeria, PAN-AFRICA | REST | ✅ | ✅ | [Link](https://flutterwave.com/docs) | ❌ | ✅ Active |
| [Paystack](https://paystack.com) | Nigeria, Ghana, Kenya, SA | REST | ✅ | ✅ | [Link](https://paystack.com/docs) | ❌ | ✅ Active |
| [M-Pesa](https://safaricom.com/m-pesa) | Kenya, Tanzania, Mozambique | REST | ✅ | ✅ | [Link](https://safaricom.com) | ✅ | ✅ Active |

### Services de Paiement par Pays / Payment Services by Country

#### Burkina Faso
- Wave - Service mobile money leader
- Orange Money - Present

#### Benin
- MoovMoney - Service principal
- MTN Mobile Money - Present

#### Cameroon
- MTN Mobile Money - Leader
- Orange Money - Present

#### Côte d'Ivoire
- MoovMoney - Leader
- Wave - Croissance rapide
- Orange Money - Present
- MTN Mobile Money - Present

#### Gabon
- MoovMoney - Leader absolu
- Airtel Money - Present

#### Ghana
- MTN Mobile Money - Leader
- Vodafone Cash
- Airtel Tigo

#### Kenya
- M-Pesa - Leader mondial
- Airtel Money
- Equitel

#### Mali
- Orange Money - Leader
- Malitel

#### Mozambique
- M-Pesa - Present
- Vodacom

#### Nigeria
- Flutterwave - Leader API
- Paystack - Acquisitions Stripe
- Opay
- Paga

#### Senegal
- Wave - Leader
- Orange Money
- Free Money

#### Tanzania
- M-Pesa - Leader
- Tigo Pesa
- Airtel Money

#### Togo
- MoovMoney - Leader
- Ecobank

#### Uganda
- MTN Mobile Money - Leader
- Airtel Money

#### Zambia
- Airtel Money - Leader
- MTN Mobile Money

---

## APIs Africaines par Catégorie

### Géolocalisation & Cartes / Geolocation & Maps

> **EN**: Map APIs optimized for African coverage, including offline capabilities.
> **FR**: APIs cartographiques optimisées pour la couverture africaine.

**[OpenStreetMap Africa](https://openstreetmap.org/africa)** — OpenStreetMap with African POI data.
`Pays couverts:` Global | `Docs:` [Link](https://wiki.openstreetmap.org/wiki/Africa) | `SDK Flutter:` [osm_flutter](https://pub.dev/packages/osm_flutter) | `SDK JS:` [leaflet](https://leafletjs.com)

**[What3Words](https://what3words.com)** — Addresses in 3 words, widely used in Africa.
`Pays couverts:` Global | `Docs:` [Link](https://docs.what3words.com) | `SDK Flutter:` [w3w_flutter](https://pub.dev/packages/w3w_flutter) | `SDK JS:` [what3words](https://www.npmjs.com/package/what3words)

**[Mapbox Africa](https://mapbox.com)** — Custom maps with Africa coverage.
`Pays couverts:` Global | `Docs:` [Link](https://docs.mapbox.com) | `SDK Flutter:` [mapbox_gl](https://pub.dev/packages/mapbox_gl) | `SDK JS:` [mapbox-gl](https://www.npmjs.com/package/mapbox-gl)

**[AfriGIS](https://afrigis.com)** — South African location services.
`Pays couverts:` South Africa | `Docs:` [Link](https://afrigis.com/developer) | `SDK Flutter:` ❌ | `SDK JS:` ✅

### Télécoms & SMS

> **EN**: USSD, SMS and OTP APIs for African telecoms.
> **FR**: APIs USSD, SMS et OTP pour les télécoms africains.

**[Africa's Talking](https://africastalking.com)** — SMS, USSD, Voice in Africa.
`Pays couverts:` 13 pays | `Docs:` [Link](https://docs.africastalking.com) | `SDK Flutter:` [flutter_ussd](https://pub.dev/packages/flutter_ussd) | `SDK JS:` [africastalking](https://www.npmjs.com/package/africastalking)

**[Multitexter](https://multitexter.com)** — Bulk SMS Nigeria.
`Pays couverts:` Nigeria | `Docs:` [Link](https://multitexter.com/developer) | `SDK Flutter:` ❌ | `SDK JS:` ✅

**[Vonage](https://vonage.com)** — Global SMS with African coverage.
`Pays couverts:` Global | `Docs:` [Link](https://developer.vonage.com) | `SDK Flutter:` [vonage](https://pub.dev/packages/vonage) | `SDK JS:` [vonage](https://www.npmjs.com/package/vonage)

### Finance & Banque / Open Banking

> **EN**: Open banking APIs for African financial institutions.
> **FR**: APIs de banque ouverte pour institutions financières africaines.

**[Paga](https://mypaga.com)** — Nigerian digital bank.
`Pays couverts:` Nigeria | `Docs:` [Link](https://paga.github.io) | `SDK Flutter:` ❌ | `SDK JS:` ✅

**[Flutterwave](https://flutterwave.com)** — Pan-African payments.
`Pays couverts:` 33 pays | `Docs:` [Link](https://flutterwave.com/docs) | `SDK Flutter:` [flutterwave](https://pub.dev/packages/flutterwave) | `SDK JS:` [flutterwave](https://www.npmjs.com/package/flutterwave)

**[Paystack](https://paystack.com)** — African payment processing.
`Pays couverts:` Nigeria, Ghana, Kenya, SA | `Docs:` [Link](https://paystack.com/docs) | `SDK Flutter:` [paystack](https://pub.dev/packages/paystack) | `SDK JS:` [paystack](https://www.npmjs.com/package/paystack)

**[saspay-js](https://github.com/berenger27/saspay-js)** — SDK JavaScript/TypeScript non officiel pour SasPay : paiements Mobile Money (MTN, Moov, Wave, Orange Money), checkout hébergé, reversements et webhooks signés. Zéro dépendance, MIT.
`Pays couverts:` Afrique | `Docs:` [Link](https://github.com/berenger27/saspay-js#readme) | `SDK Flutter:` ❌ | `SDK JS:` [saspay-js](https://www.npmjs.com/package/saspay-js)

### Identité & KYC / Identity Verification

> **EN**: Identity verification services adapted for Africa.
> **FR**: Services de vérification d'identité adaptés à l'Afrique.

**[Smile Identity](https://smileidentity.com)** — KYC for Africa.
`Pays couverts:` Nigeria, Kenya, Ghana, SA | `Docs:` [Link](https://docs.smileidentity.com) | `SDK Flutter:` [smile_identity](https://pub.dev/packages/smile_identity) | `SDK JS:` [smile-identity](https://www.npmjs.com/package/smile-identity)

**[Verified](https://verified.az)** — Identity verification Africa.
`Pays couverts:` Nigeria, Kenya, Ghana | `Docs:` [Link](https://docs.verified.az) | `SDK Flutter:` ❌ | `SDK JS:` ✅

**[YouVerify](https://youverify.ng)** — Nigerian identity verification.
`Pays couverts:` Nigeria | `Docs:` [Link](https://docs.youverify.ng) | `SDK Flutter:` ❌ | `SDK JS:` ✅

### E-commerce & Logistique / E-commerce & Logistics

> **EN**: E-commerce platforms and delivery APIs for Africa.
> **FR**: Plateformes e-commerce et APIs de livraison pour l'Afrique.

**[Jumia](https://jumia.com)** — Largest e-commerce Africa.
`Pays couverts:` 23 pays | `Docs:` [Link](https://sellercenter.jumia.com.ng/api) | `SDK Flutter:` ❌ | `SDK JS:` ✅

**[Konga](https://konga.com)** — Nigerian e-commerce.
`Pays couverts:` Nigeria | `Docs:` [Link](https://docs.konga.com) | `SDK Flutter:` ❌ | `SDK JS:` ✅

**[Sendy](https://sendy.co.ke)** — Kenyan logistics.
`Pays couverts:` Kenya, Uganda, Tanzania | `Docs:` [Link](https://developers.sendy.co.ke) | `SDK Flutter:` ❌ | `SDK JS:` ✅

**[Gokada](https://gokada.ng)** — Nigerian last-mile delivery.
`Pays couverts:` Nigeria | `Docs:` [Link](https://doc.gokada.ng) | `SDK Flutter:` ❌ | `SDK JS:` ✅

### Agriculture & Météo / Agriculture & Weather

> **EN**: Weather and agricultural APIs specific to Africa.
> **FR**: APIs météo et agricoles spécifiques à l'Afrique.

**[WeatherAPI](https://weatherapi.com)** — Weather data Africa.
`Pays couverts:` Global (Africa focus) | `Docs:` [Link](https://www.weatherapi.com) | `SDK Flutter:` [weather](https://pub.dev/packages/weather) | `SDK JS:` [weather-js](https://www.npmjs.com/package/weather-js)

**[OpenWeatherMap](https://openweathermap.org)** — Weather data.
`Pays couverts:` Global | `Docs:` [Link](https://openweathermap.org/api) | `SDK Flutter:` [openweather](https://pub.dev/packages/openweather) | `SDK JS:` [openweathermap](https://www.npmjs.com/package/openweathermap)

**[FAO](http://fao.org)** — Agricultural data.
`Pays couverts:` Global | `Docs:` [Link](http://faostat.fao.org) | `SDK Flutter:` ❌ | `SDK JS:` ✅

### Actualités Africaines / News APIs

> **EN**: News aggregation APIs for African media.
> **FR**: APIs d'agrégation de actualités pour médias africains.

**[NewsAPI](https://newsapi.org)** — Global news with Africa filter.
`Pays couv:** Global | `Docs:` [Link](https://newsapi.org/docs) | `SDK Flutter:` [news_api](https://pub.dev/packages/news_api) | `SDK JS:` [newsapi](https://www.npmjs.com/package/newsapi)

**[African News API](https://african-news-api.com)** — African news aggregation.
`Pays couverts:` Africa | `Docs:` [Link](https://docs.african-news-api.com) | `SDK Flutter:` ❌ | `SDK JS:` ✅

**[Mediastack](https://mediastack.com)** — News API with Africa coverage.
`Pays couverts:` Global | `Docs:` [Link](https://mediastack.com/docs) | `SDK Flutter:` ❌ | `SDK JS:` ✅

---

## Localisation

> **EN**: Currency formatting, i18n, and phone number handling for Africa.
> **FR**: Formatage des devises, i18n et gestion des numéros de téléphone pour l'Afrique.

### Devises Africaines / African Currencies

| Currency | Code | Symbol | Countries | Decimal | Locale Flutter | Locale JS |
|----------|------|--------|-----------|---------|----------------|-----------|
| CFA Franc BEAC | XAF | FCF | Cameroon, CAR, Chad, Congo,Equatorial Guinea, Gabon | 0 | fr_XA | fr-CM |
| CFA Franc BCEAO | XOF | CFA | Benin, Burkina, Côte d'Ivoire, Guinea-Bissau, Mali, Niger, Senegal, Togo | 0 | fr_XO | fr-BJ |
| Naira | NGN | ₦ | Nigeria | 2 | en_NG | en-NG |
| Kenyan Shilling | KES | KSh | Kenya | 2 | en_KE | en-KE |
| Ghanaian Cedi | GHS | ��� | Ghana | 2 | en_GH | en-GH |
| South African Rand | ZAR | R | South Africa | 2 | en_ZA | en-ZA |
| Uganda Shilling | UGX | USh | Uganda | 0 | en_UG | en-UG |
| Tanzanian Shilling | TZS | TSh | Tanzania | 2 | sw_TZ | sw-TZ |
| Ethiopian Birr | ETB | Br | Ethiopia | 2 | en_ET | en-ET |
| Egyptian Pound | EGP | E£ | Egypt | 2 | ar_EG | ar-EG |
| Moroccan Dirham | MAD | د.م. | Morocco | 2 | ar_MA | ar-MA |
| Congolese Franc | CDF | FC | DRC | 2 | fr_CD | fr-CD |
| Guinean Franc | GNF | FG | Guinea | 0 | fr_GN | fr-GN |

### i18n Flutter

```dart
import 'package:intl/intl.dart';

// Formatage FCFA (XAF)
final xaf = NumberFormat.currency(
  locale: 'fr_GA',
  symbol: 'FCFA',
  decimalDigits: 0,
);
print(xaf.format(50000)); // 50 000 FCFA

// Formatage Naira Nigerian
final ngn = NumberFormat.currency(
  locale: 'en_NG',
  symbol: '₦',
);
print(ngn.format(15000)); // ₦15,000.00
```

### i18n Next.js

```javascript
import Intl from 'intl';

// Formatage XAF
const xaf = new Intl.NumberFormat('fr-GA', {
  style: 'currency',
  currency: 'XAF',
  minimumFractionDigits: 0,
});
console.log(xaf.format(50000)); // 50 000 XAF

// Formatage KES
const kes = new Intl.NumberFormat('en-KE', {
  style: 'currency',
  currency: 'KES',
});
console.log(kes.format(1500)); // KSh1,500.00
```

### Formatage Téléphone / Phone Number Formatting

> **EN**: Using `libphonenumber` for African phone numbers.
> **FR**: Utilisation de `libphonenumber` pour numéros africains.

```dart
import 'package:libphonenumber/phonenumber.dart';

void main() async {
  // Format Nigeria
  final parsed = await PhoneNumber.parse('+2348030000000', region: 'NG');
  print(parsed.format()); // +234 803 000 0000

  // Format Kenya
  final kenya = await PhoneNumber.parse('+254700000000', region: 'KE');
  print(kenya.format()); // +254 700 000 000

  // Format Senegal
  final senegal = await PhoneNumber.parse('+221700000000', region: 'SN');
  print(senegal.format()); // +221 70 000 00 00
}
```

### LanguesAfricaines / African Languages

> **EN**: RTL support for Arabic, and African local languages.
> **FR**: Support RTL pour Arabe et langues locales africaines.

| Language | Code | Direction | Countries |
|----------|------|-----------|------------|
| Arabic | ar | RTL | Egypt, Morocco, Algeria |
| French | fr | LTR | West & Central Africa |
| English | en | LTR | East & Southern Africa |
| Swahili | sw | LTR | Kenya, Tanzania, Uganda |
| Lingala | ln | LTR | DRC, Republic of Congo |
| Wolof | wo | LTR | Senegal, Gambia |
| Yoruba | yo | LTR | Nigeria |
| Zulu | zu | LTR | South Africa |
| Amharic | am | LTR | Ethiopia |

---

## Optimisation Low-Bandwidth

> **EN**: Tips for optimizing apps for African network conditions.
> **FR**: Conseils pour optimiser les applications pour les conditions réseau africaines.

### Flutter

- **cached_network_image**: Cache images locally
- **flutter_image_compress**: Compress images before upload
- **pagination**: Implement infinite scroll with pagination
- **offline-first**: Use Hive or Isar for local storage
- **shimmer**: Skeleton loading placeholders
- **connectivity_plus**: Detect network status
- **deferred components**: Split APK for size

### React / Next.js

- **Dynamic Imports**: Code splitting
- **WebP**: Image format optimization
- **Service Workers**: Offline caching
- **Skeleton Loaders**: Loading states
- **Lazy Loading**: Lazy load components
- **SWR**: Offline-first data fetching
- **next-offline**: Offline support

### Firebase

- **Firestore Offline Persistence**: Enable offline
- **Security Rules**: Optimize indexes
- **Composite Indexes**: Reduce reads

### Cloudinary

- **Auto Format**: Automatic WebP/AVIF
- **Quality Auto**: Adaptive quality
- **Responsive Breakpoints**: Optimized images

---

## Templates Starter

### Flutter Africa Starter

> **EN**: Flutter template pre-configured for African markets.
> **FR**: Template Flutter pré-configuré pour marchés africains.

| Feature | Implementation |
|---------|----------------|
| State Management | Riverpod 2 |
| Routing | GoRouter 14 |
| Payments | CinetPay + MoovMoney ready |
| Localization | FR/EN with AR support |
| Currency | XAF, XOF, NGN, KES, GHS |
| Offline | Hive + Isar |
| Firebase | Auth, Firestore, Cloud Functions |

**[Download Flutter Africa Starter](templates/flutter-africa-starter/README.md)**

### Next.js Africa Starter

> **EN**: Next.js template with African payment integration.
> **FR**: Template Next.js avec intégration paiement africain.

| Feature | Implementation |
|---------|----------------|
| Framework | Next.js 15 |
| Styling | TailwindCSS |
| Payments | CinetPay SDK |
| i18n | next-i18next FR/EN/AR |
| Database | Firebase Firestore |
| Auth | Firebase Auth |
| Forms | React Hook Form |

**[Download Next.js Africa Starter](templates/nextjs-africa-starter/README.md)**

---

## Build Your Own

> **EN**: Step-by-step tutorials to build African-style apps.
> **FR**: Tutoriels étape par étape pour construire des applications style africaines.

### Mobile Money App

> **EN**: Build your own Mobile Money app with Flutter.
> **FR**: Construis ton propre app Mobile Money avec Flutter.

- **Niveau**: Intermédiaire
- **Durée**: ~8 heures
- **Stack**: Flutter + Firebase + MoovMoney
- **Features**: Send money, history, recharge, notifications

**[View Tutorial](docs/build-your-own/mobile-money-app.md)**

### Marketplace App

> **EN**: Build a Jumia-style marketplace.
> **FR**: Construis un marketplace type Jumia.

- **Niveau**: Intermédiaire
- **Durée**: ~12 heures
- **Stack**: Next.js + Firebase + Cloudinary
- **Features**: Product listings, cart, checkout, orders

**[View Tutorial](docs/build-your-own/marketplace-app.md)**

### Delivery App

> **EN**: Build a delivery tracking app.
> **FR**: Construis une app de livraison.

- **Niveau**: Intermédiaire
- **Durée**: ~10 heures
- **Stack**: Flutter + GoRouter + Maps
- **Features**: Real-time tracking, driver assignment

**[View Tutorial](docs/build-your-own/delivery-app.md)**

### News Aggregator

> **EN**: Build an African news aggregator.
> **FR**: Construis un agrégateur de news africain.

- **Niveau**: Débutant
- **Durée**: ~6 heures
- **Stack**: Next.js + NewsAPI
- **Features**: News feed, categories, bookmarks

**[View Tutorial](docs/build-your-own/news-aggregator.md)**

---

## Maps & Géolocalisation

> **EN**: Addresses and geolocation challenges in Africa.
> **FR**: Défis d'adresses et géolocalisations en Afrique.

### Problèmes Spécifiques / Specific Challenges

- **No addresses**: Informal address systems
- **Bad GPS**: Inaccurate coordinates
- **Limited coverage**: Google Maps incomplete
- **Power cuts**: Offline maps essential

### Solutions Recommandées

| Solution | Use Case | Offline | Countries |
|----------|----------|---------|------------|
| OpenStreetMap | POI data | ✅ | All |
| What3Words | Address system | Limited | All |
| Mapbox | Custom maps | ✅ | All |
|HERE Maps| Navigation | ✅ | Major cities |
| GeoNGN| Nigeria addresses | ✅ | Nigeria |

### Tutorials

**[Africa Maps Guide](docs/maps-geolocation/africa-maps.md)**

**[Address Systems](docs/maps-geolocation/address-systems.md)**

---

## Communauté & Ressources

### Communautés / Communities

- **[African Developers Discord](https://discord.gg/african-devs)** — Discord pour développeurs africains
- **[Droidcon Africa](https://droidcon.africa)** — Android conference Africa
- **[Flutter Africa](https://flutter.africa)** — Flutter developers Africa
- **[DevC Africa](https://developers.google.com/community/devc/africa)** — Google Dev communities Africa
- **[SheEcodes Africa](https://sheecodes.africa)** — Women in tech Africa

### Conférences / Conferences

| Conference | Country | Focus | Date |
|------------|---------|-------|------|
| Droidcon Africa | Kenya | Android | Oct |
| Flutter Forward | Kenya | Flutter | Jan |
| Tech in Lagos | Nigeria | General | June |
| Africa Tech Summit | Ethiopia | General | Nov |
| Jozi Tech | South Africa | General | March |

### Blogs & Newsletters

- **[Andela Blog](https://andela.com/blog)**
- **[Flutter Africa Blog](https://flutter.africa/blog)**
- **[TechCabal](https://techcabal.com)**
- **[WeeTracker](https://weetracker.com)**

### Podcasts

- **[AfroTech Weekly](https://afrotechweekly.com)**
- **[Tech in Lagos Podcast](https://techinlagos.com/podcast)**

---

## Contributing

> **EN**: See CONTRIBUTING.md for how to add resources.
> **FR**: Voir CONTRIBUTING.md pour comment ajouter des ressources.

Proposez vos ressources via:
- **Pull Request**: Ajoutez directement
- **Issue**: Proposez une ressource
- **Discussion**: Discutez des idées

**[Read Contributing Guide](CONTRIBUTING.md)**

---

## License

MIT License - Inspired by [awesome](https://github.com/sindresorhus/awesome), [public-apis](https://github.com/public-apis/public-apis), [build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)

---

**Maintenu par la communauté dev africaine — Basé à Koulamoutou, Gabon 🇬🇦**

Made with ❤️ from Africa 🌍
