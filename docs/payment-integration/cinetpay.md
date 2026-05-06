# Integration Guide CinetPay / Guide d'intégration CinetPay

> **EN**: Complete integration guide for CinetPay aggregator API.
> **FR**: Guide complet d'intégration de l'API agrégateur CinetPay.

## Overview

| Feature | Value |
|---------|-------|
| API Type | REST API |
| Countries | 17 pays africain |
| Payment Methods | Mobile Money, Cards, Bank Transfer |
| Sandbox | Available |
| Dashboard | Yes |
| Settlement | J+1 to J+3 |

## Pays Supportés / Supported Countries

| Country | Mobile Money | Cards | Status |
|---------|-------------|-------|--------|
| Cameroon | MTN, Orange | ✅ | Active |
| Côte d'Ivoire | MTN, Orange, Wave | ✅ | Active |
| Senegal | Orange, Free | ✅ | Active |
| Mali | Orange | ✅ | Active |
| Togo | Moov | ✅ | Active |
| Benin | MTN, Moov | ✅ | Active |
| Burkina Faso | Orange, Wave | ✅ | Active |
| Gabon | Airtel | ✅ | Active |
| Congo | Airtel, M-Pesa | ✅ | Active |
| DRC | Airtel, Orange | ✅ | Active |
| Nigeria | 9Mobile | ✅ | Active |
| Ghana | MTN, Vodafone | ✅ | Active |
| Kenya | M-Pesa, Airtel | ✅ | Active |
| Tanzania | M-Pesa | ✅ | Active |
| Uganda | MTN, Airtel | ✅ | Active |
| Zambia | Airtel | ✅ | Active |
| Madagascar | Telma | ✅ | Active |

---

## Obtention des Credentials / Getting Credentials

### 1. Inscription / Registration

1. Visit [CinetPay Merchant Portal](https://merchant.cinetpay.com)
2. Create business account
3. Complete KYC verification
4. Generate API keys

### 2. Environment

| Environment | URL |
|-------------|-----|
| Sandbox | https://sandbox.cinetpay.com |
| Production | https://api.cinetpay.com |

### 3. API Keys

```
CINETPAY_API_KEY=your_api_key
CINETPAY_SITE_ID=your_site_id
```

---

## Flux de Paiement / Payment Flow

### Option 1: Checkout Redirect

```
┌─────────┐    ┌───────────┐    ┌────────────┐    ┌─────────┐
│ Client  │───>│ Your App  │───>│  CinetPay │───>│  Bank   │
│         │    │          │    │  Checkout │    │ /Mobile │
└─────────┘    └───────────┘    └────────────┘    └─────────┘
     │                              │                   │
     │<─────────────────────────<─│                   │
     │    Redirect with token    │                   │
     │                              │<────────────────>│
     │                              │   Status webhook │
```

### Option 2: API Directe / Direct API

```
┌─────────┐    ┌───────────┐    ┌────────────┐    ┌─────────┐
│ Client  │───>│ Your App  │───>│  CinetPay  │───>│  Bank   │
│         │    │ (Backend) │    │      API   │    │ /Mobile │
└─────────┘    └───────────┘    └────────────┘    └─────────┘
```

---

## Endpoints

### 1. Initialize Payment / Initialiser

```http
POST /v2/payment
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "amount": 5000,
  "currency": "XOF",
  "transaction_id": "TX123456",
  "description": "Order #123",
  "return_url": "https://yourapp.com/return",
  "notify_url": "https://yourapp.com/webhook",
  "customer_name": "John Doe",
  "customer_email": "john@example.com",
  "customer_phone": "+2250700000000",
  "country": "CI",
  "channels": ["MOBILE_MONEY", "CARD"]
}
```

### 2. Verify Payment / Vérifier

```http
POST /v2/payment/check
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "transaction_id": "TX123456"
}
```

### 3. Refund / Rembourser

```http
POST /v2/payment/refund
Authorization: Bearer {api_key}
Content-Type: application/json

{
  "transaction_id": "TX123456",
  "amount": 5000,
  "reason": "Customer request"
}
```

---

## Webhook Configuration / Configuration Webhook

### Signature Verification

```dart
// Dart webhook verification
import 'dart:convert';
import 'package:crypto/crypto.dart';

bool verifyWebhookSignature(String payload, String signature, String secret) {
  final expected = Hmac(sha256, utf8.encode(secret))
      .convert(utf8.encode(payload))
      .toString();
  return signature == expected;
}
```

```javascript
// JavaScript webhook verification
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secret) {
  const expected = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');
  return signature === expected;
}
```

### Webhook Events

| Event | Description |
|-------|-------------|
| PAYMENT_SUCCESS | Paiement réussi |
| PAYMENT_FAILED | Paiement échoué |
| PAYMENT_REFUNDED | Remboursement effectué |
| CHARGEBACK | Contestation |

---

## Exemple Flutter / Flutter Example

### Dependencies

```yaml
dependencies:
  dio: ^5.4.0
  flutter_riverpod: ^2.4.9
  crypto: ^3.0.3
```

### Service CinetPay

```dart
// lib/services/cinetpay_service.dart
import 'package:dio/dio.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:crypto/crypto.dart';
import 'dart:convert';

enum CinetPayEnvironment { sandbox, production }

class CinetPayConfig {
  final String apiKey;
  final String siteId;
  final CinetPayEnvironment environment;

  const CinetPayConfig({
    required this.apiKey,
    required this.siteId,
    required this.environment,
  });
}

class CinetPaymentRequest {
  final int amount;
  final String currency;
  final String transactionId;
  final String description;
  final String returnUrl;
  final String notifyUrl;
  final String customerName;
  final String customerEmail;
  final String customerPhone;
  final String country;
  final List<String> channels;

  const CinetPaymentRequest({
    required this.amount,
    required this.currency,
    required this.transactionId,
    required this.description,
    required this.returnUrl,
    required this.notifyUrl,
    required this.customerName,
    required this.customerEmail,
    required this.customerPhone,
    required this.country,
    this.channels = const ['MOBILE_MONEY', 'CARD'],
  });

  Map<String, dynamic> toJson() => {
    'amount': amount,
    'currency': currency,
    'transaction_id': transactionId,
    'description': description,
    'return_url': returnUrl,
    'notify_url': notifyUrl,
    'customer_name': customerName,
    'customer_email': customerEmail,
    'customer_phone': customerPhone,
    'country': country,
    'channels': channels.join(','),
  };
}

class CinetPaymentResponse {
  final String transactionId;
  final String status;
  final String? paymentToken;
  final String? checkoutUrl;
  final String? message;
  final String? code;

  const CinetPaymentResponse({
    required this.transactionId,
    required this.status,
    this.paymentToken,
    this.checkoutUrl,
    this.message,
    this.code,
  });

  factory CinetPaymentResponse.fromJson(Map<String, dynamic> json) {
    return CinetPaymentResponse(
      transactionId: json['transaction_id'] ?? '',
      status: json['status'] ?? '',
      paymentToken: json['payment_token'],
      checkoutUrl: json['checkout_url'],
      message: json['message'],
      code: json['code'],
    );
  }
}

class CinetPayService {
  final Dio _dio;
  final CinetPayConfig _config;

  CinetPayService(this._config, this._dio);

  String get _baseUrl => _config.environment == CinetPayEnvironment.sandbox
      ? 'https://sandbox.cinetpay.com'
      : 'https://api.cinetpay.com';

  Future<CinetPaymentResponse> initialize(CinetPaymentRequest request) async {
    try {
      final response = await _dio.post(
        '$_baseUrl/v2/payment',
        data: {
          ...request.toJson(),
          'api_key': _config.apiKey,
          'site_id': _config.siteId,
        },
      );

      return CinetPaymentResponse.fromJson(response.data);
    } on DioException catch (e) {
      throw CinetPayException(
        code: e.response?.data?['code'] ?? 'UNKNOWN',
        message: e.response?.data?['message'] ?? e.message ?? 'Error',
      );
    }
  }

  Future<CinetPaymentResponse> verify(String transactionId) async {
    try {
      final response = await _dio.post(
        '$_baseUrl/v2/payment/check',
        data: {
          'transaction_id': transactionId,
          'api_key': _config.apiKey,
          'site_id': _config.siteId,
        },
      );

      return CinetPaymentResponse.fromJson(response.data['transaction']);
    } on DioException catch (e) {
      throw CinetPayException(
        code: e.response?.data?['code'] ?? 'UNKNOWN',
        message: e.response?.data?['message'] ?? e.message ?? 'Error',
      );
    }
  }

  bool verifyWebhook(String payload, String signature) {
    final expected = Hmac(sha256, utf8.encode(_config.apiKey))
        .convert(utf8.encode(payload))
        .toString();
    return signature == expected;
  }
}

class CinetPayException implements Exception {
  final String code;
  final String message;

  const CinetPayException({required this.code, required this.message});

  @override
  String toString() => 'CinetPayException: [$code] $message';
}

// Providers
final cinetPayConfigProvider = Provider<CinetPayConfig>((ref) {
  return const CinetPayConfig(
    apiKey: 'YOUR_API_KEY',
    siteId: 'YOUR_SITE_ID',
    environment: CinetPayEnvironment.sandbox,
  );
});

final cinetPayServiceProvider = Provider<CinetPayService>((ref) {
  return CinetPayService(
    ref.watch(cinetPayConfigProvider),
    Dio(BaseOptions(
      connectTimeout: const Duration(seconds: 30),
      receiveTimeout: const Duration(seconds: 30),
    )),
  );
});
```

### Intégration Flutter avec Checkout

```dart
// lib/screens/payment_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:url_launcher/url_launcher.dart';
import '../services/cinetpay_service.dart';

class CinetPaymentScreen extends ConsumerStatefulWidget {
  const CinetPaymentScreen({super.key});

  @override
  ConsumerState<CinetPaymentScreen> createState() => _CinetPaymentScreenState();
}

class _CinetPaymentScreenState extends ConsumerState<CinetPaymentScreen> {
  final _formKey = GlobalKey<FormState>();
  final _amountController = TextEditingController();
  final _nameController = TextEditingController();
  final _emailController = TextEditingController();
  final _phoneController = TextEditingController();
  bool _isLoading = false;

  Future<void> _initiatePayment() async {
    if (!_formKey.currentState!.validate()) return;

    setState(() => _isLoading = true);

    try {
      final service = ref.read(cinetPayServiceProvider);
      final request = CinetPaymentRequest(
        amount: int.parse(_amountController.text),
        currency: 'XOF',
        transactionId: 'TX${DateTime.now().millisecondsSinceEpoch}',
        description: 'Payment for order',
        returnUrl: 'https://myapp.com/return',
        notifyUrl: 'https://myapp.com/api/webhook',
        customerName: _nameController.text,
        customerEmail: _emailController.text,
        customerPhone: _phoneController.text,
        country: 'CI',
      );

      final response = await service.initialize(request);

      if (response.checkoutUrl != null && mounted) {
        final uri = Uri.parse(response.checkoutUrl!);
        if (await canLaunchUrl(uri)) {
          await launchUrl(uri, mode: LaunchMode.externalApplication);
        }
      }

      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Transaction: ${response.transactionId}')),
        );
      }
    } on CinetPayException catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text('Error: ${e.message}'),
            backgroundColor: Colors.red,
          ),
        );
      }
    } finally {
      if (mounted) setState(() => _isLoading = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('CinetPay Payment')),
      body: Form(
        key: _formKey,
        child: ListView(
          padding: const EdgeInsets.all(16),
          children: [
            TextFormField(
              controller: _nameController,
              decoration: const InputDecoration(labelText: 'Full Name'),
              validator: (v) => v?.isEmpty ?? true ? 'Required' : null,
            ),
            const SizedBox(height: 12),
            TextFormField(
              controller: _emailController,
              keyboardType: TextInputType.emailAddress,
              decoration: const InputDecoration(labelText: 'Email'),
              validator: (v) => v?.isEmpty ?? true ? 'Required' : null,
            ),
            const SizedBox(height: 12),
            TextFormField(
              controller: _phoneController,
              keyboardType: TextInputType.phone,
              decoration: const InputDecoration(labelText: 'Phone'),
              validator: (v) => v?.isEmpty ?? true ? 'Required' : null,
            ),
            const SizedBox(height: 12),
            TextFormField(
              controller: _amountController,
              keyboardType: TextInputType.number,
              decoration: const InputDecoration(labelText: 'Amount (XOF)'),
              validator: (v) {
                if (v?.isEmpty ?? true) return 'Required';
                if (int.tryParse(v!) == null) return 'Invalid amount';
                return null;
              },
            ),
            const SizedBox(height: 24),
            ElevatedButton(
              onPressed: _isLoading ? null : _initiatePayment,
              child: _isLoading
                  ? const CircularProgressIndicator()
                  : const Text('Pay with CinetPay'),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## Exemple Next.js / Next.js Example

### Service CinetPay

```typescript
// lib/cinetpay.ts
import axios, { AxiosInstance } from 'axios';

interface CinetPayConfig {
  apiKey: string;
  siteId: string;
  environment: 'sandbox' | 'production';
}

interface PaymentRequest {
  amount: number;
  currency: string;
  transactionId: string;
  description: string;
  returnUrl: string;
  notifyUrl: string;
  customerName: string;
  customerEmail: string;
  customerPhone: string;
  country: string;
  channels?: string[];
}

interface PaymentResponse {
  transactionId: string;
  status: string;
  paymentToken?: string;
  checkoutUrl?: string;
  message?: string;
}

export class CinetPayService {
  private client: AxiosInstance;
  private config: CinetPayConfig;

  constructor(config: CinetPayConfig) {
    this.config = config;
    const baseUrl = config.environment === 'sandbox'
      ? 'https://sandbox.cinetpay.com'
      : 'https://api.cinetpay.com';

    this.client = axios.create({
      baseURL: baseUrl,
      timeout: 30000,
    });
  }

  async initializePayment(request: PaymentRequest): Promise<PaymentResponse> {
    try {
      const response = await this.client.post('/v2/payment', {
        ...request,
        api_key: this.config.apiKey,
        site_id: this.config.siteId,
        channels: request.channels?.join(',') || 'MOBILE_MONEY,CARD',
      });

      return response.data;
    } catch (error: any) {
      const data = error.response?.data;
      throw new Error(data?.message || error.message);
    }
  }

  async verifyPayment(transactionId: string): Promise<PaymentResponse> {
    try {
      const response = await this.client.post('/v2/payment/check', {
        transaction_id: transactionId,
        api_key: this.config.apiKey,
        site_id: this.config.siteId,
      });

      return response.data.transaction;
    } catch (error: any) {
      const data = error.response?.data;
      throw new Error(data?.message || error.message);
    }
  }

  verifyWebhook(payload: string, signature: string): boolean {
    const crypto = require('crypto');
    const expected = crypto
      .createHmac('sha256', this.config.apiKey)
      .update(payload)
      .digest('hex');
    return signature === expected;
  }
}

export const cinetPayConfig: CinetPayConfig = {
  apiKey: process.env.CINETPAY_API_KEY || '',
  siteId: process.env.CINETPAY_SITE_ID || '',
  environment: (process.env.CINETPAY_ENV as 'sandbox' | 'production') || 'sandbox',
};

export const cinetPay = new CinetPayService(cinetPayConfig);
```

### Webhook Handler

```typescript
// pages/api/webhook.ts
import type { NextApiRequest, NextApiResponse } from 'next';
import { cinetPay } from '../../lib/cinetpay';

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  const signature = req.headers['x-cinetpay-signature'] as string;
  const payload = JSON.stringify(req.body);

  if (!cinetPay.verifyWebhook(payload, signature)) {
    return res.status(401).json({ error: 'Invalid signature' });
  }

  const event = req.body.event;

  switch (event) {
    case 'PAYMENT_SUCCESS':
      const transactionId = req.body.transaction_id;
      console.log('Payment succeeded:', transactionId);
      break;
    case 'PAYMENT_FAILED':
      console.log('Payment failed:', req.body);
      break;
  }

  res.status(200).json({ received: true });
}
```

---

## Test avec Cartes Sandbox / Testing with Sandbox Cards

### Cartes de Test / Test Cards

| Card Number | Type | Expected Result |
|------------|------|-----------------|
| 4000000000000002 | Visa | Success |
| 4000000000009995 | Visa | Decline |
| 4242424242424242 | Mastercard | Success |
| 5555555555554444 | Mastercard | Success |

### Tests Mobile Money

| Operator | Test Number | Code |
|---------|------------|------|
| MTN | +237 670000000 | Default PIN |
| Orange | +225 0700000000 | Default PIN |
| Wave | +221 770000000 | Default PIN |

---

## Passage en Production / Production Go-Live

### Documents Requis / Required Documents

| Document | Description |
|----------|-------------|
| Business Registration | RC/PV |
| KYC | CNI/Passeport |
| Bank Account Proof | Relevé bancaire |
| Tax Card | Impôt sur revenu |
| Terms of Service | CGV signés |

### Délais / Timeline

| Step | Delay |
|------|-------|
| Account Creation | Immediate |
| KYC Verification | 24-48h |
| Sandbox Testing | 1-2 days |
| Production Approval | 3-5 days |
| First Transaction | Same day |

### Checklist Production

- [ ] Compte vérifié et approuvé
- [ ] API keys production générées
- [ ] Webhook URL en HTTPS
- [ ] Signature verification implémentée
- [ ] Retry logic configurée
- [ ] Logging complet
- [ ] Dashboard vérifié
- [ ] Support contact configuré

---

## Ressources / Resources

- [CinetPay Merchant Portal](https://merchant.cinetpay.com)
- [API Documentation](https://docs.cinetpay.com)
- [Status Page](https://status.cinetpay.com)
- [Support](support@cinetpay.com)