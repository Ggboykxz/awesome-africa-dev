# Flutter Low-Bandwidth Optimization Guide

> **EN**: Complete guide to optimizing Flutter apps for African network conditions.
> **FR**: Guide complet d'optimisation des apps Flutter pour conditions réseau africaines.

## Overview

African network conditions often feature:
- **Slow 2G/3G connections** in rural areas
- **Intermittent connectivity** with frequent drops
- **High latency** (500ms+ to servers)
- **Limited data plans** (MB not GB)
- **Shared devices** with multiple users

This guide provides concrete solutions for each challenge.

---

## Image Optimization

### cached_network_image

> **EN**: Efficient image caching for Flutter.
> **FR**: Mise en cache eficiente des images Flutter.

```yaml
dependencies:
  cached_network_image: ^3.3.1
```

```dart
import 'package:cached_network_image/cached_network_image.dart';

Widget build(BuildContext context) {
  return CachedNetworkImage(
    imageUrl: 'https://example.com/image.jpg',
    placeholder: (context, url) => ShimmerLoading(),
    errorWidget: (context, url, error) => Icon(Icons.error),
    fadeOutDuration: Duration(milliseconds: 200),
    fadeInDuration: Duration(milliseconds: 200),
    memCacheWidth: 300,
    maxWidthDiskCache: 600,
  );
}
```

### flutter_image_compress

> **EN**: Compress images before upload.
> **FR**: Compresser les images avant upload.

```yaml
dependencies:
  flutter_image_compress: ^2.1.0
```

```dart
import 'package:flutter_image_compress/flutter_image_compress.dart';
import 'dart:io';

Future<File?> compressImage(File file, {int quality = 70}) async {
  final dir = await getTemporaryDirectory();
  final target = '${dir.path}/compressed_${DateTime.now().millisecondsSinceEpoch}.jpg';

  final result = await FlutterImageCompress.compressAndGetFile(
    file.absolute.path,
    target,
    quality: quality,
    minWidth: 800,
    minHeight: 800,
  );

  return result != null ? File(result.path) : null;
}
```

### Cloudinary URL Transformations

```dart
import 'package:cloudinary_url_gen/cloudinary_url_gen.dart';
import 'package:cloudinary_dart/cloudinary.dart';

final cloudinary = Cloudinary.fromString('cloud://your_cloud_name');

String getOptimizedUrl(String publicId) {
  final url = cloudinary.url
    .uploadTag(publicId)
    .format(Format.auto())
    .quality(Quality.auto());
  
  return url.toString();
}

String getThumbnail(String publicId) {
  final url = cloudinary.url
    .uploadTag(publicId)
    .format(Format.auto())
    .quality(Quality.auto())
    .width(200)
    .height(200)
    .crop(Crop.fill());
  
  return url.toString();
}
```

---

## Pagination

### infinite_scroll_pagination

```yaml
dependencies:
  infinite_scroll_pagination: ^4.0.0
```

```dart
import 'package:infinite_scroll_pagination/infinite_scroll_pagination.dart';

class ProductListPage extends StatefulWidget {
  @override
  _ProductListPageState createState() => _ProductListPageState();
}

class _ProductListPageState extends State<ProductListPage> {
  static const _pageSize = 20;
  final PagingController<int, Product> _pagingController =
      PagingController(firstPageKey: 0);

  @override
  void initState() {
    _pagingController.addPageRequestListener((pageKey) {
      _fetchPage(pageKey);
    });
    super.initState();
  }

  Future<void> _fetchPage(int pageKey) async {
    try {
      final products = await fetchProducts(pageKey, _pageSize);
      final isLastPage = products.length < _pageSize;
      
      _pagingController.appendPage(products, isLastPage ? null : pageKey + 1);
    } catch (error) {
      _pagingController.error = error;
    }
  }

  @override
  Widget build(BuildContext context) {
    return PagedListView<int, Product>(
      pagingController: _pagingController,
      builderDelegate: PagedChildBuilderDelegate<Product>(
        itemBuilder: (context, product, index) => ProductCard(product: product),
        firstPageProgressIndicatorBuilder: (context) => ShimmerLoading(),
        newPageProgressIndicatorBuilder: (context) => Center(
          child: CircularProgressIndicator(),
        ),
      ),
    );
  }

  @override
  void dispose() {
    _pagingController.dispose();
    super.dispose();
  }
}
```

---

## Offline-First Architecture

### Hive Setup

```yaml
dependencies:
  hive: ^2.2.3
  hive_flutter: ^1.1.0
```

```dart
import 'package:hive_flutter/hive_flutter.dart';

class LocalStorageService {
  static const String productsBox = 'products';
  static const String cartBox = 'cart';

  static Future<void> init() async {
    await Hive.initFlutter();
    await Hive.openBox(productsBox);
    await Hive.openBox(cartBox);
  }

  static Box getProductsBox() => Hive.box(productsBox);
  static Box getCartBox() => Hive.box(cartBox);

  static Future<void> cacheProducts(List<Product> products) async {
    final box = getProductsBox();
    await box.clear();
    for (final product in products) {
      await box.put(product.id, product.toJson());
    }
  }

  static List<Product> getCachedProducts() {
    final box = getProductsBox();
    return box.values.map((json) => Product.fromJson(Map<String, dynamic>.from(json)).toList();
  }
}
```

### Isar Setup

```yaml
dependencies:
  isar: ^3.1.0
  isar_flutter_libs: ^3.1.0
```

```dart
import 'package:isar/isar.dart';

@collection
class Product {
  Id id = Isar.autoIncrement;
  late String name;
  late double price;
  late String imageUrl;
  late DateTime cachedAt;

  Index()
  get idxCachedAt => cachedAt;
}

class OfflineFirstService {
  late Isar isar;

  Future<void> init() async {
    final dir = await getApplicationDocumentsDirectory();
    isar = await Isar.open(
      [ProductSchema],
      directory: dir.path,
    );
  }

  Future<void> cacheProducts(List<Product> products) async {
    await isar.writeTxn(() async {
      await isar.products.putAll(products);
    });
  }

  Future<List<Product>> getProducts({bool fromCache = true}) async {
    if (fromCache) {
      return await isar.products.where().findAll();
    }
    
    try {
      final products = await fetchProductsOnline();
      await cacheProducts(products);
      return products;
    } catch (e) {
      return await isar.products.where().findAll();
    }
  }
}
```

---

## Loading States

### Shimmer Loading

```yaml
dependencies:
  shimmer: ^3.0.0
```

```dart
import 'package:shimmer/shimmer.dart';

Widget shimmerLoading() {
  return Shimmer.fromColors(
    baseColor: Colors.grey[300]!,
    highlightColor: Colors.grey[100]!,
    child: ListView.builder(
      itemCount: 5,
      itemBuilder: (context, index) => Padding(
        padding: EdgeInsets.all(16),
        child: Row(
          children: [
            Container(
              width: 80,
              height: 80,
              color: Colors.white,
            ),
            SizedBox(width: 16),
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Container(
                    height: 16,
                    width: double.infinity,
                    color: Colors.white,
                  ),
                  SizedBox(height: 8),
                  Container(
                    height: 12,
                    width: 100,
                    color: Colors.white,
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    ),
  );
}
```

### Skeleton Loader

```yaml
dependencies:
  skeleton_loader: ^2.0.0
```

```dart
import 'package:skeleton_loader/skeleton_loader.dart';

Widget build(BuildContext context) {
  return SkeletonLoader(
    builder: ListView.builder(
      itemCount: 5,
      itemBuilder: (context, index) => ListTile(
        leading: CircleAvatar(backgroundColor: Colors.white),
        title: Container(height: 16, color: Colors.white),
        subtitle: Container(height: 12, color: Colors.white, margin: EdgeInsets.only(top: 4)),
      ),
    ),
  );
}
```

---

## Connectivity Detection

### connectivity_plus

```yaml
dependencies:
  connectivity_plus: ^5.0.2
```

```dart
import 'package:connectivity_plus/connectivity_plus.dart';

class NetworkService {
  final Connectivity _connectivity = Connectivity();
  
  Stream<List<ConnectivityResult>> get onConnectivityChanged => 
      _connectivity.onConnectivityChanged;

  Future<bool> isConnected() async {
    final result = await _connectivity.checkConnectivity();
    return !result.contains(ConnectivityResult.none);
  }

  Future<ConnectivityResult> getConnectionType() async {
    final result = await _connectivity.checkConnectivity();
    return result.first;
  }
}
```

### Network-Aware Widget

```dart
class NetworkAwareWidget extends StatelessWidget {
  final Widget onlineChild;
  final Widget offlineChild;

  const NetworkAwareWidget({
    required this.onlineChild,
    required this.offlineChild,
  });

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<List<ConnectivityResult>>(
      stream: context.read<NetworkService>().onConnectivityChanged,
      builder: (context, snapshot) {
        final isOnline = !snapshot.hasError && 
            !snapshot.data!.contains(ConnectivityResult.none);
        
        return isOnline ? onlineChild : offlineChild;
      },
    );
  }
}
```

---

## APK Size Optimization

### Deferred Components

```yaml
# pubspec.yaml
flutter:
  deferred-components:
    - payments_module
    - analytics_module
```

### App Bundling

```dart
// Run specific only
flutter build appbundle --target-platform android-arm64

// Split per ABI
flutter build apk --split-per-abi
```

### Proguard Rules

```proguard
# android/app/proguard-rules.pro
-keepattributes Signature
-keepattributes *Annotation*
-dontwarn okhttp3.**
-dontwarn okio.**
-keep class com.example.** { *; }
```

---

## Firebase Optimization

### Firestore Offline Persistence

```dart
// firestore settings
final settings = FirebaseFirestore.instance
    .settings
    .withCacheOptions(
      const CacheSettings(
        cacheSizeBytes: FirebaseFirestoreCacheCacheSizeUnlimited,
      ),
    );

// Enable offline persistence
FirebaseFirestore.instance.settings = settings;
```

### Composite Indexes

```json
// firestore.indexes.json
{
  "indexes": [
    {
      "collectionGroup": "products",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "category", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    }
  ]
}
```

---

## Best Practices

### Summary Checklist

| Practice | Impact | Implementation |
|----------|--------|----------------|
| Image Compression | High | flutter_image_compress |
| Image Caching | High | cached_network_image |
| Pagination | High | infinite_scroll_pagination |
| Offline-First | High | Hive or Isar |
| Shimmer Loading | Medium | shimmer package |
| Connectivity Check | High | connectivity_plus |
| APK Split | Medium | --split-per-abi |
| Lazy Loading | Medium | Deferred components |

---

## Resources

- [cached_network_image](https://pub.dev/packages/cached_network_image)
- [flutter_image_compress](https://pub.dev/packages/flutter_image_compress)
- [hive_flutter](https://pub.dev/packages/hive_flutter)
- [isar](https://pub.dev/packages/isar)
- [shimmer](https://pub.dev/packages/shimmer)
- [connectivity_plus](https://pub.dev/packages/connectivity_plus)