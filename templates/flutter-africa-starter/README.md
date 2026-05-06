# Flutter Africa Starter

> **EN**: Flutter template pre-configured for African markets.
> **FR**: Template Flutter pré-configuré pour marchés africains.

A production-ready Flutter starter template with all the necessary configurations for building apps for African markets.

---

## Features

| Feature | Implementation |
|---------|--------------|
| State Management | Riverpod 2 |
| Routing | GoRouter 14 |
| Payments | CinetPay + MoovMoney ready |
| Localization | FR/EN with AR support |
| Currency | XAF, XOF, NGN, KES, GHS |
| Offline Storage | Hive + Isar ready |
| Firebase | Auth, Firestore, Cloud Functions |

### Tech Stack

- **Flutter**: 3.x
- **Dart**: 3.x
- **State Management**: Riverpod 2.x
- **Routing**: GoRouter 14.x
- **HTTP Client**: Dio 5.x
- **Local Storage**: Hive / Isar
- **Firebase**: Latest

---

## Quick Start

### 1. Clone the Template

```bash
git clone https://github.com/africa-dev/flutter-africa-starter.git my-africa-app
cd my-africa-app
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Configure Firebase

Create a Firebase project at [firebase.google.com](https://firebase.google.com) and download `google-services.json`.

Place it in:
- Android: `android/app/google-services.json`
- iOS: `ios/Runner/GoogleService-Info.plist`

### 4. Configure Payment Gateway (CinetPay)

Update `.env` file:

```
CINETPAY_API_KEY=your_api_key
CINETPAY_SITE_ID=your_site_id
CINETPAY_ENV=sandbox
```

### 5. Run the App

```bash
flutter run
```

---

## Project Structure

```
lib/
├── main.dart
├── app.dart
├── core/
│   ├── constants/
│   │   ├── app_constants.dart
│   │   ├── currencies.dart
│   │   └── regions.dart
│   ├── theme/
│   │   └── app_theme.dart
│   ├── utils/
│   │   ├── currency_formatter.dart
│   │   ├── phone_formatter.dart
│   │   └── validators.dart
│   └── router/
│       └── app_router.dart
├── models/
│   └── (your models)
├── services/
│   ├── auth_service.dart
│   ├── payment_service.dart
│   ├── storage_service.dart
│   └── network_service.dart
├── providers/
│   ├── auth_provider.dart
│   ├── payment_provider.dart
│   └── locale_provider.dart
├── l10n/
│   ├── app_en.arb
│   ├── app_fr.arb
│   └── app_ar.arb
└── screens/
    ├── splash/
    ├── auth/
    ├── home/
    └── (your screens)
```

---

## Currency Support

### Pre-configured Currencies

| Currency | Code | Symbol | Countries |
|----------|------|--------|----------|
| CFA Franc BEAC | XAF | FCF A | Cameroon, Gabon, Congo |
| CFA Franc BCEAO | XOF | CFA | Senegal, Côte d'Ivoire, Mali |
| Naira | NGN | ₦ | Nigeria |
| Kenyan Shilling | KES | KSh | Kenya |
| Ghanaian Cedi | GHS | GH₵ | Ghana |

### Usage

```dart
import 'package:flutterAfricaStarter/core/utils/currency_formatter.dart';

class CurrencyFormatter {
  static String formatXAF(int amount) {
    return NumberFormat.currency(
      locale: 'fr_GA',
      symbol: 'FCFA',
      decimalDigits: 0,
    ).format(amount);
  }

  static String formatNGN(int amount) {
    return NumberFormat.currency(
      locale: 'en_NG',
      symbol: '₦',
      decimalDigits: 2,
    ).format(amount);
  }
}
```

---

## Localization

### Supported Languages

| Language | Code | Direction | Status |
|----------|------|-----------|--------|
| English | en | LTR | ✅ |
| French | fr | LTR | ✅ |
| Arabic | ar | RTL | ✅ |

### Configuration

```dart
// lib/app.dart
import 'package:flutter_localizations/flutter_localizations.dart';

MaterialApp(
  localizationsDelegates: [
    AppLocalizations.delegate,
    GlobalMaterialLocalizations.delegate,
    GlobalWidgetsLocalizations.delegate,
    GlobalCupertinoLocalizations.delegate,
  ],
  supportedLocales: AppLocalizations.supportedLocales,
)
```

### ARB Files

- `lib/l10n/app_en.arb` - English
- `lib/l10n/app_fr.arb` - French
- `lib/l10n/app_ar.arb` - Arabic (RTL)

---

## Payment Integration

### CinetPay

```dart
import 'package:flutterAfricaStarter/services/payment_service.dart';

final paymentService = PaymentService(
  apiKey: 'YOUR_API_KEY',
  siteId: 'YOUR_SITE_ID',
  environment: PaymentEnvironment.sandbox,
);

final result = await paymentService.initializePayment(
  amount: 5000,
  currency: 'XOF',
  country: 'CI',
  customerPhone: '+2250700000000',
);
```

### MoovMoney

```dart
import 'package:flutterAfricaStarter/services/moovmoney_service.dart';

final moovMoney = MoovMoneyService(
  clientId: 'YOUR_CLIENT_ID',
  clientSecret: 'YOUR_CLIENT_SECRET',
  merchantId: 'YOUR_MERCHANT_ID',
  environment: MoovMoneyEnvironment.sandbox,
);

final result = await moovMoney.initiatePayment(
  phone: '+24106000000',
  amount: 50000,
  reference: 'PAY123',
);
```

---

## Offline Support

### Hive Setup

```dart
import 'package:hive_flutter/hive_flutter.dart';

Future<void> initHive() async {
  await Hive.initFlutter();
  
  await Hive.openBox('products');
  await Hive.openBox('cart');
  await Hive.openBox('settings');
}
```

### Isar Setup

```dart
import 'package:isar/isar.dart';

Future<void> initIsar() async {
  final dir = await getApplicationDocumentsDirectory();
  
  await Isar.open(
    [ProductSchema, CartItemSchema],
    directory: dir.path,
  );
}
```

---

## Theme

### Material 3 African Theme

```dart
import 'package:flutter/material.dart';

final appTheme = ThemeData(
  useMaterial3: true,
  colorScheme: ColorScheme.fromSeed(
    seedColor: Color(0xFF1D9E75), // Africa Green
    brightness: Brightness.light,
  ),
  fontFamily: 'Inter',
  appBarTheme: AppBarTheme(
    centerTitle: true,
    elevation: 0,
  ),
  cardTheme: CardTheme(
    elevation: 2,
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(12),
    ),
  ),
);
```

---

## Network Handling

### Connectivity Plus

```dart
import 'package:connectivity_plus/connectivity_plus.dart';

final connectivity = Connectivity();

Stream<List<ConnectivityResult>> get onConnectivityChanged =>
    connectivity.onConnectivityChanged;
```

---

## Build & Release

### Debug Build

```bash
flutter build apk --debug
```

### Release Build

```bash
flutter build apk --release
```

### App Bundle

```bash
flutter build appbundle
```

---

## Configuration Checklist

- [ ] Firebase project created
- [ ] google-services.json downloaded
- [ ] CinetPay credentials added
- [ ] App name configured
- [ ] Package name updated
- [ ] Version bumped

---

## Resources

- [Flutter Documentation](https://docs.flutter.dev)
- [Riverpod](https://riverpod.dev)
- [GoRouter](https://pub.dev/packages/go_router)
- [CinetPay](https://cinetpay.com)
- [MoovMoney](https://developer.moov.com)

---

## License

MIT License

---

**Maintenu par la communauté dev africaine 🌍**