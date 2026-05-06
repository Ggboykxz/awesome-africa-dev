# African Currencies Guide / Guide des Monnaies Africaines

> **EN**: Complete reference for African currency formatting in Flutter and JavaScript.
> **FR**: Référence complète pour le formatage des devises africaines en Flutter et JavaScript.

## Overview / Vue d'Ensemble

| Currency | Code | Symbol | Countries | Decimal | ISO 4217 |
|----------|------|--------|-----------|---------|----------|
| CFA Franc BEAC | XAF | FCF A | Cameroon, CAR, Chad, Congo, Equatorial Guinea, Gabon | 0 | XAF |
| CFA Franc BCEAO | XOF | CFA | Benin, Burkina, Côte d'Ivoire, Guinea-Bissau, Mali, Niger, Senegal, Togo | 0 | XOF |
| Nigerian Naira | NGN | ₦ | Nigeria | 2 | NGN |
| Kenyan Shilling | KES | KSh | Kenya | 2 | KES |
| Ghanaian Cedi | GHS | GH₵ | Ghana | 2 | GHS |
| South African Rand | ZAR | R | South Africa | 2 | ZAR |
| Ugandan Shilling | UGX | USh | Uganda | 0 | UGX |
| Tanzanian Shilling | TZS | TSh | Tanzania | 2 | TZS |
| Ethiopian Birr | ETB | Br | Ethiopia | 2 | ETB |
| Egyptian Pound | EGP | E£ | Egypt | 2 | EGP |
| Moroccan Dirham | MAD | د.م. | Morocco | 2 | MAD |
| Congolese Franc | CDF | FC | DRC | 2 | CDF |
| Guinean Franc | GNF | FG | Guinea | 0 | GNF |

## CFA Franc (XAF) - Afrique Centrale

> **EN**: CFA Franc BEAC used in Central African countries.
> **FR**: Franc CFA BEAC utilisé dans les pays d'Afrique centrale.

### Pays / Countries

- Cameron
- Central African Republic
- Chad
- Republic of Congo
- Equatorial Guinea
- Gabon

### Caractéristiques / Characteristics

- **Symbol**: FCF A
- **Code**: XAF
- **Decimal Places**: 0 (pas de décimales)
- **Format**: 1 000 000 FCF A
- **Locale Flutter**: fr_CM

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

// Formatage XAF - Cameron
final xafCm = NumberFormat.currency(
  locale: 'fr_CM',
  symbol: 'FCFA',
  decimalDigits: 0,
);
print(xafCm.format(50000)); // 50 000 FCF A

// Formatage XAF - Gabon
final xafGa = NumberFormat.currency(
  locale: 'fr_GA',
  symbol: 'FCFA',
  decimalDigits: 0,
);
print(xafGa.format(50000)); // 50 000 FCF A

// Formatage XAF - Congo
final xafCg = NumberFormat.currency(
  locale: 'fr_CG',
  symbol: 'FCFA',
  decimalDigits: 0,
);
print(xafCg.format(50000)); // 50 000 FCF A
```

### Formatage JavaScript / JavaScript Formatting

```javascript
import Intl from 'intl';

// Formatage XAF - Cameron
const xafCm = new Intl.NumberFormat('fr-CM', {
  style: 'currency',
  currency: 'XAF',
  minimumFractionDigits: 0,
});
console.log(xafCm.format(50000)); // 50 000 XAF

// Formatage XAF - Gabon
const xafGa = new Intl.NumberFormat('fr-GA', {
  style: 'currency',
  currency: 'XAF',
  minimumFractionDigits: 0,
});
console.log(xafGa.format(50000)); // 50 000 XAF
```

---

## CFA Franc (XOF) - Afrique de l'Ouest

> **EN**: CFA Franc BCEAO used in West African countries.
> **FR**: Franc CFA BCEAO utilisé dans les pays d'Afrique de l'Ouest.

### Pays / Countries

- Benin
- Burkina Faso
- Côte d'Ivoire
- Guinea-Bissau
- Mali
- Niger
- Senegal
- Togo

### Caractéristiques / Characteristics

- **Symbol**: CFA
- **Code**: XOF
- **Decimal Places**: 0 (pas de décimales)
- **Format**: 1 000 000 CFA
- **Locale Flutter**: fr_BJ

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

// Formatage XOF - Senegal
final xofSn = NumberFormat.currency(
  locale: 'fr_SN',
  symbol: 'CFA',
  decimalDigits: 0,
);
print(xofSn.format(50000)); // 50 000 CFA

// Formatage XOF - Côte d'Ivoire
final xofCi = NumberFormat.currency(
  locale: 'fr_CI',
  symbol: 'CFA',
  decimalDigits: 0,
);
print(xofCi.format(50000)); // 50 000 CFA

// Formatage XOF - Burkina
final xofBf = NumberFormat.currency(
  locale: 'fr_BF',
  symbol: 'CFA',
  decimalDigits: 0,
);
print(xofBf.format(50000)); // 50 000 CFA

// Formatage XOF - Benin
final xofBj = NumberFormat.currency(
  locale: 'fr_BJ',
  symbol: 'CFA',
  decimalDigits: 0,
);
print(xofBj.format(50000)); // 50 000 CFA
```

### Formatage JavaScript / JavaScript Formatting

```javascript
import Intl from 'intl';

// Formatage XOF - Senegal
const xofSn = new Intl.NumberFormat('fr-SN', {
  style: 'currency',
  currency: 'XOF',
  minimumFractionDigits: 0,
});
console.log(xofSn.format(50000)); // 50 000 XOF

// Formatage XOF - Côte d'Ivoire
const xofCi = new Intl.NumberFormat('fr-CI', {
  style: 'currency',
  currency: 'XOF',
  minimumFractionDigits: 0,
});
console.log(xofCi.format(50000)); // 50 000 XOF
```

---

## Naira Nigérian (NGN)

> **EN**: Nigerian Naira used in Nigeria.
> **FR**: Naira nigérian utilisé au Nigeria.

### Caractéristiques / Characteristics

- **Symbol**: ₦
- **Code**: NGN
- **Decimal Places**: 2
- **Format**: ₦1,234.56
- **Locale Flutter**: en_NG

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

final ngn = NumberFormat.currency(
  locale: 'en_NG',
  symbol: '₦',
  decimalDigits: 2,
);
print(ngn.format(15000)); // ₦15,000.00
print(ngn.format(1500.50)); // ₦1,500.50
print(ngn.format(1000000)); // ₦1,000,000.00

// Avec devise automatique
final ngnAuto = NumberFormat.currency(
  locale: 'en_NG',
  name: 'Nigerian Naira',
  decimalDigits: 2,
);
print(ngnAuto.format(15000)); // ₦15,000.00
```

### Formatage JavaScript / JavaScript Formatting

```javascript
import Intl from 'intl';

const ngn = new Intl.NumberFormat('en-NG', {
  style: 'currency',
  currency: 'NGN',
  minimumFractionDigits: 2,
  maximumFractionDigits: 2,
});
console.log(ngn.format(15000)); // ₦15,000.00
console.log(gn.format(1500.50)); // ₦1,500.50
console.log(ngn.format(1000000)); // ₦1,000,000.00
```

### Dénominations / Denominations

| Valeur | Billet/Pièce |
|--------|--------------|
| ₦1000 | Billet |
| ₦500 | Billet |
| ₦200 | Billet |
| ₦100 | Billet |
| ₦50 | Pièce |
| ₦20 | Pièce |
| ₦10 | Pièce |
| ₦5 | Pièce |
| ₦1 | Pièce |

---

## Shilling Kényan (KES)

> **EN**: Kenyan Shilling used in Kenya.
> **FR**: Shilling kényan utilisé au Kenya.

### Caractéristiques / Characteristics

- **Symbol**: KSh
- **Code**: KES
- **Decimal Places**: 2
- **Format**: KSh1,234.56
- **Locale Flutter**: en_KE

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

final kes = NumberFormat.currency(
  locale: 'en_KE',
  symbol: 'KSh',
  decimalDigits: 2,
);
print(kes.format(1500)); // KSh1,500.00
print(kes.format(100)); // KSh100.00

// Format compact
final kesCompact = NumberFormat.compact(
  locale: 'en_KE',
);
print(kesCompact.format(1500000)); // 1.5M
```

### Formatage JavaScript / JavaScript Formatting

```javascript
import Intl from 'intl';

const kes = new Intl.NumberFormat('en-KE', {
  style: 'currency',
  currency: 'KES',
  minimumFractionDigits: 2,
});
console.log(kes.format(1500)); // KSh1,500.00
console.log(kes.format(100)); // KSh100.00
```

### Dénominations / Denominations

| Valeur | Billet/Pièce |
|--------|--------------|
| KSh1000 | Billet |
| KSh500 | Billet |
| KSh200 | Billet |
| KSh100 | Billet |
| KSh50 | Pièce |
| KSh20 | Pièce |
| KSh10 | Pièce |
| KSh5 | Pièce |
| KSh1 | Pièce |

---

## Cedi Ghanéen (GHS)

> **EN**: Ghanaian Cedi used in Ghana.
> **FR**: Cedi ghanéen utilisé au Ghana.

### Caractéristiques / Characteristics

- **Symbol**: GH₵ ou ₵
- **Code**: GHS
- **Decimal Places**: 2
- **Format**: ₵1,234.56
- **Locale Flutter**: en_GH

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

final ghs = NumberFormat.currency(
  locale: 'en_GH',
  symbol: 'GH₵',
  decimalDigits: 2,
);
print(ghs.format(1500)); // GH₵1,500.00

// Avec symbole alternatif
final ghsAlt = NumberFormat.currency(
  locale: 'en_GH',
  symbol: '₵',
  decimalDigits: 2,
);
print(ghsAlt.format(1500)); // ₵1,500.00
```

### Formatage JavaScript / JavaScript Formatting

```javascript
import Intl from 'intl';

const ghs = new Intl.NumberFormat('en-GH', {
  style: 'currency',
  currency: 'GHS',
  minimumFractionDigits: 2,
});
console.log(ghs.format(1500)); // GH₵1,500.00
```

---

## Rand Sud-Africain (ZAR)

> **EN**: South African Rand used in South Africa.
> **FR**: Rand sud-africain utilisé en Afrique du Sud.

### Caractéristiques / Characteristics

- **Symbol**: R
- **Code**: ZAR
- **Decimal Places**: 2
- **Format**: R1,234.56
- **Locale Flutter**: en_ZA

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

final zar = NumberFormat.currency(
  locale: 'en_ZA',
  symbol: 'R',
  decimalDigits: 2,
);
print(zar.format(1500)); // R1,500.00

// Sans décimales
final zarNoDec = NumberFormat.currency(
  locale: 'en_ZA',
  symbol: 'R',
  decimalDigits: 0,
);
print(zarNoDec.format(1500)); // R1,500
```

### Formatage JavaScript / JavaScript Formatting

```javascript
import Intl from 'intl';

const zar = new Intl.NumberFormat('en-ZA', {
  style: 'currency',
  currency: 'ZAR',
  minimumFractionDigits: 2,
});
console.log(zar.format(1500)); // R1,500.00
```

---

## Shilling Ougandais (UGX)

> **EN**: Ugandan Shilling used in Uganda.
> **FR**: Shilling ougandais utilisé en Ouganda.

### Caractéristiques / Characteristics

- **Symbol**: USh
- **Code**: UGX
- **Decimal Places**: 0
- **Format**: USh1,234
- **Locale Flutter**: en_UG

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

final ugx = NumberFormat.currency(
  locale: 'en_UG',
  symbol: 'USh',
  decimalDigits: 0,
);
print(ugx.format(150000)); // USh150,000
```

### Formatage JavaScript / JavaScript Formatting

```javascript
import Intl from 'intl';

const ugx = new Intl.NumberFormat('en-UG', {
  style: 'currency',
  currency: 'UGX',
  minimumFractionDigits: 0,
});
console.log(ugx.format(150000)); // UGX150,000
```

---

## Shilling Tanzanien (TZS)

> **EN**: Tanzanian Shilling used in Tanzania.
> **FR**: Shilling tanzanien utilisé en Tanzanie.

### Caractéristiques / Characteristics

- **Symbol**: TSh
- **Code**: TZS
- **Decimal Places**: 2
- **Format**: TSh1,234.56
- **Locale Flutter**: sw_TZ

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

final tzs = NumberFormat.currency(
  locale: 'sw_TZ',
  symbol: 'TSh',
  decimalDigits: 2,
);
print(tzs.format(15000)); // TSh15,000.00
```

---

## Livre Egyptienne (EGP)

> **EN**: Egyptian Pound used in Egypt (RTL).
> **FR**: Livre égyptienne utilisée en Égypte (RTL).

### Caractéristiques / Characteristics

- **Symbol**: E£ ou ج.م
- **Code**: EGP
- **Decimal Places**: 2
- **Format**: E£1,234.56
- **Direction**: RTL
- **Locale Flutter**: ar_EG

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

final egp = NumberFormat.currency(
  locale: 'ar_EG',
  symbol: 'E£',
  decimalDigits: 2,
);
print(egp.format(1500)); // ١٬٥٠٠٫٠٠ E£

// Format occidental
final egpWestern = NumberFormat.currency(
  locale: 'en_EG',
  symbol: 'E£',
  decimalDigits: 2,
);
print(egpWestern.format(1500)); // E£1,500.00
```

---

## Dirham Marocain (MAD)

> **EN**: Moroccan Dirham used in Morocco (RTL).
> **FR**: Dirham marocain utilisé au Maroc (RTL).

### Caractéristiques / Characteristics

- **Symbol**: د.م. ou MAD
- **Code**: MAD
- **Decimal Places**: 2
- **Format**: د.م. 1,234.56
- **Direction**: RTL
- **Locale Flutter**: ar_MA

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

final mad = NumberFormat.currency(
  locale: 'ar_MA',
  symbol: 'د.م.',
  decimalDigits: 2,
);
print(mad.format(1500)); // ١٬٥٠٠٫٠٠ د.م
```

---

## Franc Congolais (CDF)

> **EN**: Congolese Franc used in DRC.
> **FR**: Franc congolais utilisé en RDC.

### Caractéristiques / Characteristics

- **Symbol**: FC ou CDF
- **Code**: CDF
- **Decimal Places**: 2
- **Format**: FC 1,234.56
- **Locale Flutter**: fr_CD

### Formatage Flutter / Flutter Formatting

```dart
import 'package:intl/intl.dart';

final cdf = NumberFormat.currency(
  locale: 'fr_CD',
  symbol: 'FC',
  decimalDigits: 2,
);
print(cdf.format(15000)); // FC 15 000,00

// Avec code devise
final cdfCode = NumberFormat.currency(
  locale: 'fr_CD',
  name: 'CDF',
  decimalDigits: 2,
);
print(cdfCode.format(15000)); // 15 000,00 CDF
```

---

## Formatage desNuméro de Téléphone / Phone Number Formatting

> **EN**: Using libphonenumber for African phone numbers.
> **FR**: Utilisation de libphonenumber pour numéros africains.

### Flutter

```dart
import 'package:libphonenumber/phonenumber.dart';

void main() async {
  // Format Nigeria
  final parsed = await PhoneNumber.parse('+2348030000000', region: 'NG');
  print(parsed.format()); // +234 803 000 0000
  print(parsed.formatNational()); // 0803 000 0000

  // Format Kenya
  final kenya = await PhoneNumber.parse('+254700000000', region: 'KE');
  print(kenya.format()); // +254 700 000 000
  print(kenya.formatNational()); // 0700 000 000

  // Format Senegal
  final senegal = await PhoneNumber.parse('+221700000000', region: 'SN');
  print(senegal.format()); // +221 70 000 00 00
  print(senegal.formatNational()); // 70 000 00 00

  // Format Côte d'Ivoire
  final ci = await PhoneNumber.parse('+2250700000000', region: 'CI');
  print(ci.format()); // +225 07 00 000 000
  print(ci.formatNational()); // 07 00 000 000

  // Validation
  final isValid = await PhoneNumber.parse('+2348030000000', region: 'NG');
  print(isValid.isValid()); // true
}
```

### JavaScript

```javascript
import libphonenumber from 'google-libphonenumber';

const phoneUtil = libphonenumber.PhoneNumberUtil.getInstance();

// Format Nigeria
const nigeria = phoneUtil.parseAndKeepRawInput('+2348030000000', 'NG');
console.log(phoneUtil.format(nigeria, libphonenumber.PhoneNumberFormat.INTERNATIONAL));
// +234 803 000 0000
console.log(phoneUtil.format(nigeria, libphonenumber.PhoneNumberFormat.NATIONAL));
// 0803 000 0000

// Format Kenya
const kenya = phoneUtil.parseAndKeepRawInput('+254700000000', 'KE');
console.log(phoneUtil.format(kenya, libphonenumber.PhoneNumberFormat.INTERNATIONAL));
// +254 700 000 000
console.log(phoneUtil.format(kenya, libphonenumber.PhoneNumberFormat.NATIONAL));
// 0700 000 000

// Validation
const isValid = phoneUtil.isValidNumber(nigeria);
console.log(isValid); // true
```

---

## Formats de Date par Pays / Date Formats by Country

### Tableau de Comparaison / Comparison Table

| Pays | Format | Exemple |
|------|--------|---------|
| France | dd/MM/yyyy | 18/04/2026 |
| Nigeria | dd/MM/yyyy | 18/04/2026 |
| Kenya | dd/MM/yyyy | 18/04/2026 |
| Ghana | dd/MM/yyyy | 18/04/2026 |
| South Africa | yyyy-MM-dd | 2026-04-18 |
| Morocco | dd/MM/yyyy | 18/04/2026 |
| Egypt | dd/MM/yyyy | 18/04/2026 |
| Senegal | dd/MM/yyyy | 18/04/2026 |

### Formatage / Formatting

```dart
import 'package:intl/intl.dart';

// Format standard français
final dateFr = DateFormat('dd/MM/yyyy', 'fr_FR');
print(dateFr.format(DateTime.now())); // 18/04/2026

// Format ISO
final dateIso = DateFormat('yyyy-MM-dd');
print(dateIso.format(DateTime.now())); // 2026-04-18
```

---

## Ressources Supplémentaires / Additional Resources

- [ISO 4217 Currency Codes](https://www.iso.org/iso-4217-currency-codes.html)
- [CLDR Unicode](https://cldr.unicode.org)
- [Intl Package Flutter](https://pub.dev/packages/intl)
- [libphonenumber](https://pub.dev/packages/libphonenumber)