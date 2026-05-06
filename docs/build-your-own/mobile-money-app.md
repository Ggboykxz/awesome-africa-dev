# Build Your Own Mobile Money App

> **EN**: Complete tutorial to build a Mobile Money application from scratch.
> **FR**: Tutoriel complet pour construire une application Mobile Money de zéro.

## Project Overview

| Feature | Value |
|---------|-------|
| Level | Intermédiaire |
| Duration | ~8 hours |
| Stack | Flutter + Firebase + MoovMoney |
| Features | Send money, history, recharge, notifications |

---

## Step 1: Architecture & Data Models

### Project Structure

```
lib/
├── main.dart
├── app.dart
├── core/
│   ├── constants/
│   ├── theme/
│   └── utils/
├── models/
│   ├── user.dart
│   ├── transaction.dart
│   └── wallet.dart
├── services/
│   ├── auth_service.dart
│   ├── payment_service.dart
│   └── notification_service.dart
├── providers/
│   ├── auth_provider.dart
│   ├── wallet_provider.dart
│   └── transaction_provider.dart
├── screens/
│   ├── splash/
│   ├── auth/
│   ├── home/
│   ├── send_money/
│   ├── recharge/
│   └── history/
├── widgets/
│   └── common/
└── routes/
    └── app_router.dart
```

### Data Models

```dart
// models/user.dart
class User {
  final String id;
  final String phone;
  final String? email;
  final String? name;
  final String? avatarUrl;
  final DateTime createdAt;

  const User({
    required this.id,
    required this.phone,
    this.email,
    this.name,
    this.avatarUrl,
    required this.createdAt,
  });

  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'],
      phone: json['phone'],
      email: json['email'],
      name: json['name'],
      avatarUrl: json['avatar_url'],
      createdAt: json['created_at'].toDate(),
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'phone': phone,
    'email': email,
    'name': name,
    'avatar_url': avatarUrl,
    'created_at': createdAt,
  };
}
```

```dart
// models/transaction.dart
enum TransactionType { send, receive, recharge, payment }

enum TransactionStatus { pending, success, failed }

class Transaction {
  final String id;
  final String senderId;
  final String receiverId;
  final int amount;
  final String currency;
  final TransactionType type;
  final TransactionStatus status;
  final DateTime createdAt;
  final String? description;
  final String? reference;

  const Transaction({
    required this.id,
    required this.senderId,
    required this.receiverId,
    required this.amount,
    required this.currency,
    required this.type,
    required this.status,
    required this.createdAt,
    this.description,
    this.reference,
  });

  factory Transaction.fromJson(Map<String, dynamic> json) {
    return Transaction(
      id: json['id'],
      senderId: json['sender_id'],
      receiverId: json['receiver_id'],
      amount: json['amount'],
      currency: json['currency'],
      type: TransactionType.values.byName(json['type']),
      status: TransactionStatus.values.byName(json['status']),
      createdAt: json['created_at'].toDate(),
      description: json['description'],
      reference: json['reference'],
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'sender_id': senderId,
    'receiver_id': receiverId,
    'amount': amount,
    'currency': currency,
    'type': type.name,
    'status': status.name,
    'created_at': createdAt,
    'description': description,
    'reference': reference,
  };
}
```

---

## Step 2: Firebase Auth & Phone Verification

### Dependencies

```yaml
dependencies:
  firebase_core: ^2.24.2
  firebase_auth: ^4.16.0
  cloud_firestore: ^4.14.0
  google_fonts: ^6.1.0
  libphonenumber: ^2.0.0+plugin
```

### Auth Service

```dart
// services/auth_service.dart
import 'package:firebase_auth/firebase_auth.dart';
import 'package:cloud_firestore/cloud_firestore.dart';

class AuthService {
  final FirebaseAuth _auth = FirebaseAuth.instance;
  final FirebaseFirestore _firestore = FirebaseFirestore.instance;

  Stream<User?> get authStateChanges {
    return _auth.authStateChanges().asyncMap((user) async {
      if (user == null) return null;
      final doc = await _firestore.collection('users').doc(user.uid).get();
      if (!doc.exists) return null;
      return User.fromJson({...doc.data()!, 'id': user.uid});
    });
  }

  Future<User?> signInWithPhone(String phone, String smsCode) async {
    final credential = PhoneAuthProvider.credential(
      verificationId: _verificationId,
      smsCode: smsCode,
    );

    final user = (await _auth.signInWithCredential(credential)).user;
    if (user == null) return null;

    final doc = await _firestore.collection('users').doc(user.uid).get();
    if (!doc.exists) {
      final newUser = User(
        id: user.uid,
        phone: phone,
        createdAt: DateTime.now(),
      );
      await _firestore.collection('users').doc(user.uid).set(newUser.toJson());
      return newUser;
    }

    return User.fromJson({...doc.data()!, 'id': user.uid});
  }

  String? _verificationId;

  Future<void> sendVerificationCode(String phone) async {
    await _auth.verifyPhoneNumber(
      phoneNumber: phone,
      verificationCompleted: (credential) async {
        await _auth.signInWithCredential(credential);
      },
      verificationFailed: (error) {
        throw AuthException(error.message ?? 'Verification failed');
      },
      codeSent: (verificationId, forceResendingToken) {
        _verificationId = verificationId;
      },
      codeAutoRetrievalTimeout: (verificationId) {
        _verificationId = verificationId;
      },
    );
  }

  Future<void> signOut() async {
    await _auth.signOut();
  }
}
```

### Phone Number Validation

```dart
import 'package:libphonenumber/phonenumber.dart';

class PhoneValidator {
  static String? validate(String? value) {
    if (value == null || value.isEmpty) {
      return 'Phone number required';
    }

    try {
      final parsed = PhoneNumber.parse(value);
      if (!parsed.isValid()) {
        return 'Invalid phone number';
      }
      return null;
    } catch (e) {
      return 'Invalid phone format';
    }
  }

  static String formatInternational(String phone, String regionCode) {
    final parsed = PhoneNumber.parse(phone, region: regionCode);
    return parsed.format();
  }

  static String formatNational(String phone, String regionCode) {
    final parsed = PhoneNumber.parse(phone, region: regionCode);
    return parsed.formatNational();
  }
}
```

---

## Step 3: UI Screens

### Home Screen

```dart
// screens/home/home_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class HomeScreen extends ConsumerWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final user = ref.watch(currentUserProvider);
    final balance = ref.watch(walletBalanceProvider);

    return Scaffold(
      appBar: AppBar(
        title: Text('Mon Argent'),
        actions: [
          IconButton(
            icon: Icon(Icons.notifications),
            onPressed: () => context.push('/notifications'),
          ),
        ],
      ),
      body: RefreshIndicator(
        onRefresh: () async {
          ref.invalidate(walletBalanceProvider);
        },
        child: ListView(
          padding: EdgeInsets.all(16),
          children: [
            // Balance Card
            Card(
              child: Padding(
                padding: EdgeInsets.all(24),
                child: Column(
                  children: [
                    Text(
                      'Solde',
                      style: Theme.of(context).textTheme.titleMedium,
                    ),
                    SizedBox(height: 8),
                    Text(
                      NumberFormat.currency(
                        locale: 'fr_GA',
                        symbol: 'FCFA',
                        decimalDigits: 0,
                      ).format(balance),
                      style: Theme.of(context).textTheme.headlineLarge,
                    ),
                  ],
                ),
              ),
            ),
            SizedBox(height: 16),
            // Quick Actions
            Row(
              children: [
                Expanded(
                  child: QuickActionButton(
                    icon: Icons.send,
                    label: 'Envoyer',
                    onTap: () => context.push('/send-money'),
                  ),
                ),
                Expanded(
                  child: QuickActionButton(
                    icon: Icons.add,
                    label: 'Recharger',
                    onTap: () => context.push('/recharge'),
                  ),
                ),
                Expanded(
                  child: QuickActionButton(
                    icon: Icons.history,
                    label: 'Historique',
                    onTap: () => context.push('/history'),
                  ),
                ),
              ],
            ),
            SizedBox(height: 24),
            // Recent Transactions
            Text(
              'Transactions Récentes',
              style: Theme.of(context).textTheme.titleLarge,
            ),
            SizedBox(height: 8),
            _RecentTransactionsList(),
          ],
        ),
      ),
    );
  }
}

class QuickActionButton extends StatelessWidget {
  final IconData icon;
  final String label;
  final VoidCallback onTap;

  const QuickActionButton({
    required this.icon,
    required this.label,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: onTap,
      child: Padding(
        padding: EdgeInsets.all(16),
        child: Column(
          children: [
            CircleAvatar(
              radius: 24,
              child: Icon(icon),
            ),
            SizedBox(height: 8),
            Text(label),
          ],
        ),
      ),
    );
  }
}
```

### Send Money Screen

```dart
// screens/send_money/send_money_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:intl/intl.dart';

class SendMoneyScreen extends ConsumerStatefulWidget {
  const SendMoneyScreen({super.key});

  @override
  ConsumerState<SendMoneyScreen> createState() => _SendMoneyScreenState();
}

class _SendMoneyScreenState extends ConsumerState<SendMoneyScreen> {
  final _formKey = GlobalKey<FormState>();
  final _phoneController = TextEditingController();
  final _amountController = TextEditingController();
  final _descriptionController = TextEditingController();
  bool _isLoading = false;

  @override
  void dispose() {
    _phoneController.dispose();
    _amountController.dispose();
    _descriptionController.dispose();
    super.dispose();
  }

  Future<void> _sendMoney() async {
    if (!_formKey.currentState!.validate()) return;

    setState(() => _isLoading = true);

    try {
      final paymentService = ref.read(paymentServiceProvider);
      
      final result = await paymentService.sendMoney(
        phone: _phoneController.text,
        amount: int.parse(_amountController.text),
        currency: 'XAF',
        description: _descriptionController.text,
      );

      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text('Envoyé: ${result.reference}'),
            backgroundColor: Colors.green,
          ),
        );
        context.pop();
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text('Erreur: $e'),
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
      appBar: AppBar(
        title: Text('Envoyer de l\'argent'),
      ),
      body: Form(
        key: _formKey,
        child: ListView(
          padding: EdgeInsets.all(16),
          children: [
            TextFormField(
              controller: _phoneController,
              keyboardType: TextInputType.phone,
              decoration: InputDecoration(
                labelText: 'Numéro de téléphone',
                hintText: '+24106000000',
                prefixIcon: Icon(Icons.phone),
              ),
              validator: (value) {
                if (value == null || value.isEmpty) {
                  return 'Numéro requis';
                }
                return null;
              },
            ),
            SizedBox(height: 16),
            TextFormField(
              controller: _amountController,
              keyboardType: TextInputType.number,
              decoration: InputDecoration(
                labelText: 'Montant (FCFA)',
                hintText: '5000',
                prefixIcon: Icon(Icons.attach_money),
              ),
              validator: (value) {
                if (value == null || value.isEmpty) {
                  return 'Montant requis';
                }
                final amount = int.tryParse(value);
                if (amount == null || amount < 100) {
                  return 'Montant minimum: 100 FCF A';
                }
                return null;
              },
            ),
            SizedBox(height: 16),
            TextFormField(
              controller: _descriptionController,
              maxLines: 3,
              decoration: InputDecoration(
                labelText: 'Description (optionnel)',
                hintText: 'Pour quoi est-ce ?',
              ),
            ),
            SizedBox(height: 24),
            ElevatedButton(
              onPressed: _isLoading ? null : _sendMoney,
              child: _isLoading
                  ? CircularProgressIndicator()
                  : Text('Envoyer'),
            ),
          ],
        ),
      ),
    );
  }
}
```

### History Screen

```dart
// screens/history/history_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class HistoryScreen extends ConsumerWidget {
  const HistoryScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final transactions = ref.watch(transactionsProvider);

    return Scaffold(
      appBar: AppBar(
        title: Text('Historique'),
      ),
      body: transactions.when(
        loading: () => Center(child: CircularProgressIndicator()),
        error: (error, stack) => Center(child: Text('Erreur: $error')),
        data: (data) {
          if (data.isEmpty) {
            return Center(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Icon(Icons.history, size: 64, color: Colors.grey),
                  SizedBox(height: 16),
                  Text('Aucune transaction'),
                ],
              ),
            );
          }

          return ListView.builder(
            itemCount: data.length,
            itemBuilder: (context, index) {
              final transaction = data[index];
              return ListTile(
                leading: CircleAvatar(
                  backgroundColor: _getStatusColor(transaction.status).withOpacity(0.2),
                  child: Icon(
                    _getTransactionIcon(transaction.type),
                    color: _getStatusColor(transaction.status),
                  ),
                ),
                title: Text(
                  '${_getTypeLabel(transaction.type)} - ${transaction.amount}',
                ),
                subtitle: Text(
                  DateFormat('dd/MM/yyyy HH:mm').format(transaction.createdAt),
                ),
                trailing: Icon(
                  _getStatusIcon(transaction.status),
                  color: _getStatusColor(transaction.status),
                ),
              );
            },
          );
        },
      ),
    );
  }

  IconData _getTransactionIcon(TransactionType type) {
    switch (type) {
      case TransactionType.send:
        return Icons.arrow_upward;
      case TransactionType.receive:
        return Icons.arrow_downward;
      case TransactionType.recharge:
        return Icons.add;
      case TransactionType.payment:
        return Icons.payment;
    }
  }

  String _getTypeLabel(TransactionType type) {
    switch (type) {
      case TransactionType.send:
        return 'Envoyé';
      case TransactionType.receive:
        return 'Reçu';
      case TransactionType.recharge:
        return 'Recharge';
      case TransactionType.payment:
        return 'Paiement';
    }
  }

  Color _getStatusColor(TransactionStatus status) {
    switch (status) {
      case TransactionStatus.success:
        return Colors.green;
      case TransactionStatus.pending:
        return Colors.orange;
      case TransactionStatus.failed:
        return Colors.red;
    }
  }

  IconData _getStatusIcon(TransactionStatus status) {
    switch (status) {
      case TransactionStatus.success:
        return Icons.check_circle;
      case TransactionStatus.pending:
        return Icons.pending;
      case TransactionStatus.failed:
        return Icons.error;
    }
  }
}
```

---

## Step 4: Integration MoovMoney Sandbox

### Payment Service

```dart
// services/payment_service.dart
import 'package:dio/dio.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class PaymentService {
  final Dio _dio;
  final String _baseUrl;
  final String _merchantId;
  final String _accessToken;

  PaymentService(this._dio, this._baseUrl, this._merchantId, this._accessToken);

  Future<PaymentResult> sendMoney({
    required String phone,
    required int amount,
    required String currency,
    String? description,
  }) async {
    final response = await _dio.post(
      '$_baseUrl/v1/payments/initiate',
      data: {
        'merchant_id': _merchantId,
        'amount': amount,
        'currency': currency,
        'phone': phone,
        'reference': 'PAY${DateTime.now().millisecondsSinceEpoch}',
        'description': description,
      },
      options: Options(
        headers: {'Authorization': 'Bearer $_accessToken'},
      ),
    );

    final data = response.data;
    return PaymentResult(
      transactionId: data['transaction_id'],
      status: data['status'],
      reference: data['reference'],
      amount: amount,
      currency: currency,
      phone: phone,
    );
  }

  Future<PaymentResult> checkStatus(String transactionId) async {
    final response = await _dio.get(
      '$_baseUrl/v1/payments/$transactionId/status',
      options: Options(
        headers: {'Authorization': 'Bearer $_accessToken'},
      ),
    );

    final data = response.data;
    return PaymentResult(
      transactionId: data['transaction_id'],
      status: data['status'],
      reference: data['reference'],
      amount: data['amount'],
      currency: data['currency'],
      phone: data['phone'],
    );
  }
}

class PaymentResult {
  final String transactionId;
  final String status;
  final String reference;
  final int amount;
  final String currency;
  final String phone;

  const PaymentResult({
    required this.transactionId,
    required this.status,
    required this.reference,
    required this.amount,
    required this.currency,
    required this.phone,
  });
}
```

---

## Step 5: Transaction State Management

### Providers

```dart
// providers/transaction_provider.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

final transactionsProvider = StreamProvider<List<Transaction>>((ref) {
  final authService = ref.watch(authServiceProvider);
  final user = ref.watch(currentUserProvider);

  if (user == null) return Stream.value([]);

  return FirebaseFirestore.instance
      .collection('transactions')
      .where('sender_id', isEqualTo: user.id)
      .orderBy('created_at', descending: true)
      .snapshots()
      .map((snapshot) => snapshot.docs.map((doc) => Transaction.fromJson(doc.data())).toList());
});

final walletBalanceProvider = FutureProvider<int>((ref) async {
  final user = ref.watch(currentUserProvider);
  if (user == null) return 0;

  final doc = await FirebaseFirestore.instance
      .collection('wallets')
      .doc(user.id)
      .get();

  return doc.data()?['balance'] ?? 0;
});
```

---

## Step 6: Push Notifications

### Firebase Cloud Messaging

```yaml
dependencies:
  firebase_messaging: ^14.6.5
```

```dart
// services/notification_service.dart
import 'package:firebase_messaging/firebase_messaging.dart';

class NotificationService {
  static Future<void> init() async {
    final messaging = FirebaseMessaging.instance;
    
    await messaging.requestPermission(
      alert: true,
      announcement: false,
      badge: true,
      carPlay: false,
      criticalAlert: false,
      provisional: false,
    });

    FirebaseMessaging.onMessage.listen(_handleMessage);
    FirebaseMessaging.onMessageOpenedApp.listen(_handleMessage);
  }

  static void _handleMessage(RemoteMessage message) {
    // Show local notification
  }
}
```

---

## Step 7: Security

### Biometric Authentication

```yaml
dependencies:
  local_auth: ^2.1.8
```

```dart
import 'package:local_auth/local_auth.dart';

class BiometricService {
  final LocalAuthentication _auth = LocalAuthentication();

  Future<bool> canCheckBiometrics => _auth.canCheckBiometrics;
  Future<bool> authenticate() async {
    return await _auth.authenticate(
      localizedReason: 'Authentifiez-vous pour accéder',
      options: AuthenticationOptions(
        stickyAuth: true,
        biometricOnly: true,
      ),
    );
  }
}
```

### PIN Protection

```dart
class PinService {
  static Future<bool> verifyPin(String enteredPin, String storedPin) async {
    final hash = _hashPin(enteredPin);
    return hash == storedPin;
  }

  static String _hashPin(String pin) {
    // Use proper hashing (bcrypt, argon2)
    return pin.hashCode.toString();
  }
}
```

---

## Step 8: Testing & Deployment

### Build Debug APK

```bash
flutter build apk --debug
```

### Build Release APK

```bash
flutter build apk --release
```

### Checklist Final

- [ ] Firebase configured
- [ ] Auth with phone verification working
- [ ] Send money flow implemented
- [ ] History view working
- [ ] Notifications configured
- [ ] Security (biometric/PIN) implemented
- [ ] Tests passing
- [ ] APK builds successfully

---

## Resources

- [Firebase Flutter SDK](https://firebase.google.com/docs/flutter/setup)
- [MoovMoney API](https://developer.moov.com)
- [Flutter Riverpod](https://riverpod.dev)