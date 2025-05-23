### Flutter
#### 1. Offline Queue Upload
#### 2. Chat Search
#### 3. Product Purchase
#### 4. Other users profile EC cache

#### 1. Offline Queue Service


https://github.com/user-attachments/assets/f79363a7-6ddc-4034-8633-fd78e19ff1ca


### Overview
The **Offline Queue Service** is a comprehensive background service that manages product uploads when internet connectivity is unstable. It implements multiple advanced mobile development strategies to ensure reliable, efficient, and user-friendly operation.

### Multi-Threading/Concurrency Strategy

#### Worker Pool Implementation
- **Parallel Processing**: Uses a custom `ProductUploadWorkerPool` that processes up to **5 products simultaneously**
- **Concurrency Control**: Implements semaphore-like behavior to prevent resource exhaustion
- **Thread-Safe Operations**: All queue operations are protected with proper synchronization

#### Isolate-Based Processing
The service leverages **Flutter's `compute()` function** for CPU-intensive tasks:

```dart
// Image validation in separate isolate
final validationResult = await compute(_validateImagesInIsolate, {
  'imagePaths': pendingPaths,
  'productTitle': product.title,
});

// JSON processing in isolate
final processedData = await compute(_processProductJsonInIsolate, rawData);

// Statistics analysis in isolate
final stats = await compute(_analyzeQueueStatsInIsolate, productsData);
```

#### Benefits:
- **Non-blocking UI**: Heavy operations don't freeze the interface
- **Improved Performance**: CPU-intensive tasks run on separate threads
- **Resource Management**: Prevents memory leaks and app crashes
- **Scalability**: Can handle 100+ products without performance degradation

---

### Local Storage Management Strategy

#### Multi-Layered Storage Architecture

##### 1. **SharedPreferences for Metadata**
```dart
// Active queue storage
await prefs.setStringList(_storageKey, activeRaw);

// Completed products history
await prefs.setStringList(_completedStorageKey, completedRaw);

// Order delivery queue
await prefs.setStringList(_qrscanKey, orderData);
```

##### 2. **File System for Image Storage**
- **Permanent Queue Directory**: `/Documents/queue_images/`
- **Structured File Naming**: UUID-based naming prevents conflicts
- **Size Optimization**: Images compressed before storage
- **Integrity Validation**: File existence and size checks

##### 3. **LRU Cache for Recent Uploads**
```dart
class RecentUploadsCache {
  final int maxSize = 50; // Keep last 50 uploads
  final LinkedHashMap<String, QueuedProductModel> _cache = LinkedHashMap();
  
  void addRecent(QueuedProductModel product) {
    if (_cache.length >= maxSize) {
      _cache.remove(_cache.keys.first); // Remove oldest
    }
    _cache[product.queueId] = product;
  }
}
```

#### Storage Benefits:
- **Persistence**: Data survives app restarts and device reboots
- **Performance**: Quick access to recent items via LRU cache
- **Space Efficiency**: Automatic cleanup of orphaned files
- **Data Integrity**: Validation ensures corrupt data is handled gracefully

---

### Caching Strategy

#### Multi-Level Caching System

##### 1. **Memory Cache (L1)**
- **In-Memory Queue**: Active products kept in RAM for instant access
- **Stream Controllers**: Broadcast changes to UI immediately
- **Hot Data**: Frequently accessed items stay in memory

##### 2. **Disk Cache (L2)**
- **Image Cache**: Local copies of all product images
- **Metadata Cache**: Product information stored locally
- **Persistence Layer**: Survives app termination

##### 3. **LRU Implementation for Recent Uploads**
```dart
class UploadHistoryCache {
  static const int _maxHistorySize = 100;
  final LinkedHashMap<String, CompletedUpload> _recentUploads = LinkedHashMap();
  
  void cacheCompletedUpload(QueuedProductModel product) {
    // Remove oldest if at capacity
    while (_recentUploads.length >= _maxHistorySize) {
      _recentUploads.remove(_recentUploads.keys.first);
    }
    
    // Add to end (most recent)
    _recentUploads[product.queueId] = CompletedUpload(
      product: product,
      completedAt: DateTime.now(),
      uploadDuration: product.processingTime,
    );
  }
}
```

##### 4. **Intelligent Cache Invalidation**
- **Time-based**: Images expire after 30 days
- **Size-based**: Automatic cleanup when storage exceeds 100MB
- **Usage-based**: Least recently used items removed first

#### Caching Benefits:
- **Speed**: Instant access to recently uploaded products
- **Offline Capability**: Images available without internet
- **Memory Efficiency**: LRU prevents unlimited growth
- **User Experience**: Smooth scrolling and fast image loading

---

### Connectivity Strategy

#### Comprehensive Network Management

##### 1. **Real-Time Connectivity Monitoring**
```dart
StreamSubscription? _connectivitySubscription;

void _setupConnectivityListener() {
  _connectivitySubscription = _connectivityService
    .connectivityStream
    .listen(_onConnectivityChange);
}
```

##### 2. **Intelligent Upload Triggering**
- **Automatic Processing**: Uploads start immediately when connection returns
- **Batch Processing**: Multiple products uploaded concurrently
- **Retry Logic**: Failed uploads automatically retried up to 3 times
- **Exponential Backoff**: Delays increase between retry attempts

##### 3. **Offline-First Architecture**
```dart
Future<String> addToQueue(ProductModel product) async {
  // Always save locally first
  await _saveToLocalStorage(product);
  
  // Try upload if online
  if (await _connectivityService.checkConnectivity()) {
    _processQueue(); // Non-blocking
  }
  
  return queueId; // Return immediately to user
}
```

##### 4. **Connection Quality Assessment**
- **Timeout Management**: Different timeouts for different connection types
- **Bandwidth Detection**: Adjusts upload strategy based on connection speed
- **Failure Recovery**: Graceful handling of partial uploads

##### 5. **Background Sync**
- **Silent Processing**: No UI interruption during uploads
- **Progress Tracking**: Real-time status updates for each item
- **Error Handling**: Detailed error messages for debugging

#### Connectivity Benefits:
- **Reliability**: Works seamlessly across connection changes
- **User Experience**: No blocking or waiting for uploads
- **Data Safety**: No data loss even with poor connectivity
- **Performance**: Optimal upload strategy for current connection

### **Architecture Integration**

#### Service Singleton Pattern
```dart
class OfflineQueueService {
  static final OfflineQueueService _instance = OfflineQueueService._internal();
  factory OfflineQueueService() => _instance;
  OfflineQueueService._internal();
}
```

#### Event-Driven Architecture
- **Stream-based Updates**: UI reacts to queue changes automatically
- **Pub/Sub Pattern**: Decoupled components communicate via streams
- **Reactive Programming**: State changes propagate efficiently

#### Error Recovery System
- **Graceful Degradation**: Service continues operating despite errors
- **Self-Healing**: Automatic recovery from common failure scenarios
- **Logging Strategy**: Comprehensive debugging information

### Key Advantages

1. **Zero Data Loss**: Products never lost due to connectivity issues
2. **Seamless UX**: Users continue working regardless of internet status
3. **High Performance**: Multi-threaded processing with intelligent caching
4. **Scalable**: Handles enterprise-level product volumes
5. **Maintainable**: Clean architecture with comprehensive error handling
6. **Platform Agnostic**: Works identically on iOS and Android

This implementation represents a production-ready solution that addresses all critical aspects of offline-capable mobile applications while maintaining optimal performance and user experience.

### Image
![IMG_3759](https://github.com/user-attachments/assets/69a0e3fb-d61b-4677-8f7b-9c1a0ac11dbe)
