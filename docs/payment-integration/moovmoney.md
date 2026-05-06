# Integration Guide MoovMoney / Guide d'intégration MoovMoney

> **EN**: Complete integration guide for MoovMoney payment API.
> **FR**: Guide complet d'intégration de l'API de paiement MoovMoney.

## Overview

| Feature | Value |
|---------|-------|
| API Type | REST OAuth2 |
| Countries | Gabon, Togo, Benin, Côte d'Ivoire |
| Sandbox | Available |
| Production | Requires approval |
| USSD | Available |
| Transaction Fees | 1% - 1.5% |

## Obtention des Credentials / Getting Credentials

### 1. Creation Compte Developer / Developer Account Creation

1. Visit [Moov Developer Portal](https://developer.moov.com)
2. Create account with business registration
3. Submit KYC documents
4. Wait for approval (24-72h)

### 2. Environment / Environments

| Environment | URL | Description |
|-------------|-----|-------------|
| Sandbox | https://api-sandbox.moov.com | Testing |
| Production | https://api.moov.com | Live transactions |

### 3. Credentials Required

```
CLIENT_ID=your_client_id
CLIENT_SECRET=your_client_secret
MERCHANT_ID=your_merchant_id
```

---

## Endpoints Principaux / Main Endpoints

### 1. Initiate Payment / Initier un paiement

```http
POST /v1/payments/initiate
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "merchant_id": "MERCHANT123",
  "amount": 50000,
  "currency": "XAF",
  "phone": "+24106000000",
  "reference": "PAYREF123456",
  "description": "Payment description"
}
```

### 2. Check Payment Status / Vérifier le statut

```http
GET /v1/payments/{transaction_id}/status
Authorization: Bearer {access_token}
```

### 3. Refund / Remboursement

```http
POST /v1/payments/{transaction_id}/refund
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "amount": 50000,
  "reason": "Customer request"
}
```

### 4. Transaction History / Historique

```http
GET /v1/transactions?from=2024-01-01&to=2024-12-31
Authorization: Bearer {access_token}
```

---

## Exemple Flutter Complet / Complete Flutter Example

### Dependencies

```yaml
# pubspec.yaml
dependencies:
  dio: ^5.4.0
  flutter_riverpod: ^2.4.9
  freezed_annotation: ^2.4.1
  json_annotation: ^4.8.1

dev_dependencies:
  build_runner: ^2.4.8
  freezed: ^2.4.6
  json_serializable: ^6.7.1
```

### Modèles / Models

```dart
// lib/models/payment_request.dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'payment_request.freezed.dart';
part 'payment_request.g.dart';

@freezed
class PaymentRequest with _$PaymentRequest {
  const factory PaymentRequest({
    required String merchantId,
    required int amount,
    required String currency,
    required String phone,
    required String reference,
    String? description,
  }) = _PaymentRequest;

  factory PaymentRequest.fromJson(Map<String, dynamic> json) =>
      _$PaymentRequestFromJson(json);
}
```

```dart
// lib/models/payment_response.dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'payment_response.freezed.dart';
part 'payment_response.g.dart';

@freezed
class PaymentResponse with _$PaymentResponse {
  const factory PaymentResponse({
    required String transactionId,
    required String status,
    required int amount,
    required String currency,
    required String phone,
    required String reference,
    required DateTime createdAt,
    String? message,
    String? errorCode,
  }) = _PaymentResponse;

  factory PaymentResponse.fromJson(Map<String, dynamic> json) =>
      _$PaymentResponseFromJson(json);
}
```

### Service MoovMoney

```dart
// lib/services/moovmoney_service.dart
import 'package:dio/dio.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../models/payment_request.dart';
import '../models/payment_response.dart';

enum MoovMoneyEnvironment { sandbox, production }

class MoovMoneyConfig {
  final String clientId;
  final String clientSecret;
  final String merchantId;
  final MoovMoneyEnvironment environment;

  const MoovMoneyConfig({
    required this.clientId,
    required this.clientSecret,
    required this.merchantId,
    required this.environment,
  });
}

class MoovMoneyService {
  final Dio _dio;
  final MoovMoneyConfig _config;
  String? _accessToken;

  MoovMoneyService(this._config, this._dio);

  String get _baseUrl => _config.environment == MoovMoneyEnvironment.sandbox
      ? 'https://api-sandbox.moov.com'
      : 'https://api.moov.com';

  Future<String> _getAccessToken() async {
    if (_accessToken != null) return _accessToken!;

    final response = await _dio.post(
      '$_baseUrl/oauth/token',
      data: {
        'client_id': _config.clientId,
        'client_secret': _config.clientSecret,
        'grant_type': 'client_credentials',
      },
    );

    _accessToken = response.data['access_token'];
    return _accessToken!;
  }

  Future<PaymentResponse> initiatePayment(PaymentRequest request) async {
    try {
      final token = await _getAccessToken();

      final response = await _dio.post(
        '$_baseUrl/v1/payments/initiate',
        data: {
          'merchant_id': _config.merchantId,
          'amount': request.amount,
          'currency': request.currency,
          'phone': request.phone,
          'reference': request.reference,
          'description': request.description,
        },
        options: Options(
          headers: {'Authorization': 'Bearer $token'},
        ),
      );

      return PaymentResponse.fromJson(response.data);
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }

  Future<PaymentResponse> checkStatus(String transactionId) async {
    try {
      final token = await _getAccessToken();

      final response = await _dio.get(
        '$_baseUrl/v1/payments/$transactionId/status',
        options: Options(
          headers: {'Authorization': 'Bearer $token'},
        ),
      );

      return PaymentResponse.fromJson(response.data);
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }

  Future<PaymentResponse> refund(String transactionId, int amount, String reason) async {
    try {
      final token = await _getAccessToken();

      final response = await _dio.post(
        '$_baseUrl/v1/payments/$transactionId/refund',
        data: {
          'amount': amount,
          'reason': reason,
        },
        options: Options(
          headers: {'Authorization': 'Bearer $token'},
        ),
      );

      return PaymentResponse.fromJson(response.data);
    } on DioException catch (e) {
      throw _handleError(e);
    }
  }

  MoovMoneyException _handleError(DioException e) {
    final data = e.response?.data;
    final errorCode = data?['error_code'] ?? 'UNKNOWN';
    final message = data?['message'] ?? e.message ?? 'Unknown error';

    return MoovMoneyException(
      code: errorCode,
      message: message,
    );
  }
}

class MoovMoneyException implements Exception {
  final String code;
  final String message;

  const MoovMoneyException({required this.code, required this.message});

  @override
  String toString() => 'MoovMoneyException: [$code] $message';
}

// Providers
final moovMoneyConfigProvider = Provider<MoovMoneyConfig>((ref) {
  return const MoovMoneyConfig(
    clientId: 'YOUR_CLIENT_ID',
    clientSecret: 'YOUR_CLIENT_SECRET',
    merchantId: 'YOUR_MERCHANT_ID',
    environment: MoovMoneyEnvironment.sandbox,
  );
});

final dioProvider = Provider<Dio>((ref) {
  return Dio(BaseOptions(
    connectTimeout: const Duration(seconds: 30),
    receiveTimeout: const Duration(seconds: 30),
  ));
});

final moovMoneyServiceProvider = Provider<MoovMoneyService>((ref) {
  return MoovMoneyService(
    ref.watch(moovMoneyConfigProvider),
    ref.watch(dioProvider),
  );
});
```

### UI Integration

```dart
// lib/screens/payment_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../models/payment_request.dart';
import '../services/moovmoney_service.dart';

class PaymentScreen extends ConsumerStatefulWidget {
  const PaymentScreen({super.key});

  @override
  ConsumerState<PaymentScreen> createState() => _PaymentScreenState();
}

class _PaymentScreenState extends ConsumerState<PaymentScreen> {
  final _formKey = GlobalKey<FormState>();
  final _phoneController = TextEditingController();
  final _amountController = TextEditingController();
  bool _isLoading = false;

  @override
  void dispose() {
    _phoneController.dispose();
    _amountController.dispose();
    super.dispose();
  }

  Future<void> _processPayment() async {
    if (!_formKey.currentState!.validate()) return;

    setState(() => _isLoading = true);

    try {
      final service = ref.read(moovMoneyServiceProvider);
      final request = PaymentRequest(
        merchantId: 'MERCHANT123',
        amount: int.parse(_amountController.text),
        currency: 'XAF',
        phone: _phoneController.text,
        reference: 'PAY${DateTime.now().millisecondsSinceEpoch}',
        description: 'Test payment',
      );

      final response = await service.initiatePayment(request);

      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text('Payment ${response.status}: ${response.transactionId}'),
            backgroundColor: response.status == 'SUCCESS'
                ? Colors.green
                : Colors.orange,
          ),
        );
      }
    } on MoovMoneyException catch (e) {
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
      appBar: AppBar(title: const Text('MoovMoney Payment')),
      body: Form(
        key: _formKey,
        child: Padding(
          padding: const EdgeInsets.all(16.0),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              TextFormField(
                controller: _phoneController,
                keyboardType: TextInputType.phone,
                decoration: const InputDecoration(
                  labelText: 'Phone Number',
                  hintText: '+24106000000',
                  prefixIcon: Icon(Icons.phone),
                ),
                validator: (value) {
                  if (value == null || value.isEmpty) {
                    return 'Enter phone number';
                  }
                  return null;
                },
              ),
              const SizedBox(height: 16),
              TextFormField(
                controller: _amountController,
                keyboardType: TextInputType.number,
                decoration: const InputDecoration(
                  labelText: 'Amount (FCFA)',
                  hintText: '5000',
                  prefixIcon: Icon(Icons.attach_money),
                ),
                validator: (value) {
                  if (value == null || value.isEmpty) {
                    return 'Enter amount';
                  }
                  if (int.tryParse(value) == null) {
                    return 'Enter valid amount';
                  }
                  return null;
                },
              ),
              const SizedBox(height: 24),
              ElevatedButton(
                onPressed: _isLoading ? null : _processPayment,
                child: _isLoading
                    ? const CircularProgressIndicator()
                    : const Text('Pay with MoovMoney'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

---

## Exemple React/Next.js / React/Next.js Example

### Dependencies

```bash
npm install axios swr react-hook-form
```

### Service

```typescript
// lib/moovmoney.ts
import axios, { AxiosInstance } from 'axios';

interface MoovMoneyConfig {
  clientId: string;
  clientSecret: string;
  merchantId: string;
  environment: 'sandbox' | 'production';
}

interface PaymentRequest {
  merchantId: string;
  amount: number;
  currency: string;
  phone: string;
  reference: string;
  description?: string;
}

interface PaymentResponse {
  transactionId: string;
  status: string;
  amount: number;
  currency: string;
  phone: string;
  reference: string;
  createdAt: string;
  message?: string;
  errorCode?: string;
}

export class MoovMoneyService {
  private client: AxiosInstance;
  private config: MoovMoneyConfig;
  private accessToken: string | null = null;

  constructor(config: MoovMoneyConfig) {
    this.config = config;
    const baseUrl = config.environment === 'sandbox'
      ? 'https://api-sandbox.moov.com'
      : 'https://api.moov.com';

    this.client = axios.create({
      baseURL: baseUrl,
      timeout: 30000,
    });
  }

  private async getAccessToken(): Promise<string> {
    if (this.accessToken) return this.accessToken;

    const response = await this.client.post('/oauth/token', {
      client_id: this.config.clientId,
      client_secret: this.config.clientSecret,
      grant_type: 'client_credentials',
    });

    this.accessToken = response.data.access_token;
    return this.accessToken;
  }

  async initiatePayment(request: PaymentRequest): Promise<PaymentResponse> {
    try {
      const token = await this.getAccessToken();

      const response = await this.client.post<PaymentResponse>(
        '/v1/payments/initiate',
        {
          merchant_id: this.config.merchantId,
          amount: request.amount,
          currency: request.currency,
          phone: request.phone,
          reference: request.reference,
          description: request.description,
        },
        {
          headers: { Authorization: `Bearer ${token}` },
        }
      );

      return response.data;
    } catch (error: any) {
      const data = error.response?.data;
      throw new Error(data?.message || error.message);
    }
  }

  async checkStatus(transactionId: string): Promise<PaymentResponse> {
    try {
      const token = await this.getAccessToken();

      const response = await this.client.get<PaymentResponse>(
        `/v1/payments/${transactionId}/status`,
        {
          headers: { Authorization: `Bearer ${token}` },
        }
      );

      return response.data;
    } catch (error: any) {
      const data = error.response?.data;
      throw new Error(data?.message || error.message);
    }
  }

  async refund(transactionId: number, reason: string): Promise<PaymentResponse> {
    try {
      const token = await this.getAccessToken();

      const response = await this.client.post<PaymentResponse>(
        `/v1/payments/${transactionId}/refund`,
        { reason },
        {
          headers: { Authorization: `Bearer ${token}` },
        }
      );

      return response.data;
    } catch (error: any) {
      const data = error.response?.data;
      throw new Error(data?.message || error.message);
    }
  }
}

export const moovMoneyConfig: MoovMoneyConfig = {
  clientId: process.env.NEXT_PUBLIC_MOOV_CLIENT_ID || '',
  clientSecret: process.env.MOOV_CLIENT_SECRET || '',
  merchantId: process.env.NEXT_PUBLIC_MOOV_MERCHANT_ID || '',
  environment: (process.env.NEXT_PUBLIC_MOOV_ENV as 'sandbox' | 'production') || 'sandbox',
};
```

### Hook Personnalisé / Custom Hook

```typescript
// hooks/useMoovMoney.ts
import { useSWR } from 'swr';
import { MoovMoneyService, PaymentRequest, moovMoneyConfig } from '../lib/moovmoney';

const service = new MoovMoneyService(moovMoneyConfig);

export function usePayment() {
  const initiatePayment = async (request: PaymentRequest) => {
    return service.initiatePayment(request);
  };

  const checkStatus = async (transactionId: string) => {
    return service.checkStatus(transactionId);
  };

  return { initiatePayment, checkStatus };
}

export function usePaymentStatus(transactionId: string | null) {
  const { data, error, mutate } = useSWR(
    transactionId ? ['/payment/status', transactionId] : null,
    () => transactionId ? service.checkStatus(transactionId) : null
  );

  return {
    status: data,
    isLoading: !error && !data,
    isError: error,
    mutate,
  };
}
```

---

## Codes d'Erreur Courants / Common Error Codes

| Code | Description | Solution |
|------|-------------|----------|
| INSUFFICIENT_BALANCE | Solde insuffisant | Vérifier le solde Marchand |
| INVALID_PHONE | Numéro invalide | Vérifier le format |
| INVALID_AMOUNT | Montant invalide | Vérifier les limites |
| TRANSACTION_NOT_FOUND | Transaction non trouvée | Vérifier l'ID |
| NETWORK_ERROR | Erreur réseau | Réessayer plus tard |
| TIMEOUT | Transaction timeout | Vérifier le statut |
| DUPLICATE_REFERENCE | Référence dupliquée | Utiliser une nouvelle référence |

---

## Différences par Pays / Differences by Country

### Gabon

- Currency: XAF (FCFA)
- Phone format: +241 0X XXX XXX
- Limits: 5000 - 2000000 XAF
- Commission: 1%

### Togo

- Currency: XOF (FCFA)
- Phone format: +228 90 XX XX XX
- Limits: 500 - 1000000 XOF
- Commission: 1%

### Benin

- Currency: XOF (FCFA)
- Phone format: +229 6X XX XX XX
- Limits: 500 - 1000000 XOF
- Commission: 1%

### Côte d'Ivoire

- Currency: XOF (FCFA)
- Phone format: +225 07 XX XX XX XX
- Limits: 500 - 2000000 XOF
- Commission: 1%

---

## Mode USSD vs API Directe / USSD vs Direct API

### USSD

- **Avantages**: Fonctionne sans internet
- **Limits**: Transactions simples
- **UX**: Code USSD *150# ou *144#

### API Directe

- **Avantages**: Plus de fonctionnalités
- **Intégration**: SDK mobile
- **Reversal**: Remboursement automatique

---

## Checklist Mise en Production / Production Go-Live Checklist

- [ ] Compte developer approuvé
- [ ] Credentials production validés
- [ ] KYC entreprise complet
- [ ] Webhook configuré
- [ ] Certificates SSL
- [ ] Rate limiting implémenté
- [ ] Retry logic avec exponential backoff
- [ ] Logging transaction complet
- [ ] Tests en sandbox réussis
- [ ] Monitoring configuré
- [ ] Support contact défini

---

## Ressources Complémentaires / Additional Resources

- [Moov Developer Portal](https://developer.moov.com)
- [API Documentation](https://docs.moov.com)
- [Status Page](https://status.moov.com)
- [Support](support@moov.com)