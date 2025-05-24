# 1. UniMarket's Value Proposition

## Core Value Proposition

UniMarket is a **community-driven platform** that revolutionizes campus commerce by connecting university students through a secure, efficient, and intuitive marketplace specifically designed for academic needs. Our implemented features and business model create value through:

<p align="center">
    <img src="https://github.com/user-attachments/assets/b5a4f421-5899-45ae-a64f-855c7c9d3b7e" width="60%">
</p>

## Value Proposition Elements Based on Implemented Features
spri
### 1. Intuitive Academic Commerce
Our implemented features like the **Explore Screen**, **Find & Offer functionality**, and **QR-based transactions** create a seamless marketplace experience tailored specifically for university students. The LiDAR measurement tool allows precise product measurements, enhancing trust in listings.

### 2. Trust & Security
Features such as **Bluetooth proximity detection** for in-person exchanges, **QR-based delivery validation**, and **order tracking** create a secure ecosystem where students can transact with confidence. Our system for highlighting unanswered messages (waiting for 13+ days) ensures responsive sellers and builds buyer trust.

### 3. Personalized Discovery
The **AI-powered product search with Algolia**, **location-based recommendations**, and **major-specific filters** allow students to find exactly what they need based on their academic profile and physical location. Analysis of our search performance shows impressive response times (averaging 1ms), ensuring students can quickly find relevant academic materials.

<img width="1033" alt="Captura de pantalla 2025-04-25 a la(s) 9 00 59 p m" src="https://github.com/user-attachments/assets/c82bac80-f1f4-4606-a4ed-df638a458bd9" />

### 4. Convenience & Efficiency
Our **voice-powered "Finds" creation** and **gallery upload for "offer" creation** streamline the listing process, while our **cached search results** and **eventual connectivity strategies** ensure the app remains functional even with poor internet connections.

## Value Justified by Business Questions

Our implemented business questions have directly shaped our value proposition:

1. **Search Performance Metrics (Type 1 BQ)**: Our search performance analysis shows "1ms average" response times "even during peak days like April 4–5", confirming that "the AI search remains stable under load, ensuring uninterrupted discovery for users seeking academic or creative products."

2. **Peak Hours Analysis (Type 2 BQ)**: By analyzing "which are the times when users purchase orders with the most frequency", we've optimized user notifications during peak hours, showing users pop-ups to "encourage them to complete orders before stock runs out due to high traffic."

3. **Unanswered Messages Analysis (Type 2 BQ)**: Our feature that highlights messages going unanswered for too long helps "sellers avoid losing potential buyers due to unanswered messages." When sellers don't respond promptly, the system visually flags these conversations with warnings like "Waiting for 13 days – This message requires your urgent attention," which "prompts sellers to act quickly and re-engage with interested buyers, increasing the chances of closing a sale."

4. **Wishlist Conversion Analysis (Type 3 BQ)**: Our analysis of "what percentage of products that were liked/wishlisted were actually purchased by the same customer" provides insights about the wishlist feature's relevance, helping us understand how users benefit from this functionality.

## Revenue Model Justification

<img src="https://github.com/user-attachments/assets/d94799bf-b5ed-46b0-a2bc-f435ef0d0e33" width="60%">

Our implemented features support multiple revenue streams:

1. **Transaction Fees**: Our robust QR-based transaction system and secure payments support a sustainable commission structure.

2. **Sponsored Listings**: The AI-powered search and analytics pipeline provide data that allows sellers to make informed decisions about promoting their listings.

3. **Analytics & Data Services**: Our comprehensive data collection on user behavior, especially around product searches and category popularity, creates valuable insights for university departments and partner brands.

## Eventual Connectivity Solutions

Our value proposition is strengthened by robust eventual connectivity strategies:

1. **QR Code Generation**: When a seller has no connectivity but "previously checked the 'Validate a product delivery (Seller)' menu, the data needed to generate a QR code is saved locally on the device's cache, so that it can generate the validation QR without connection to the remote database."

2. **Offline Authentication**: Our system stores credentials securely using iOS Keychain, so "if the device detects that it is not connected to the internet, it will attempt to login using the locally stored credentials" and inform users they can "use the app while offline, but some features may be limited."

3. **Order Processing During Connectivity Loss**: When updating order status during network outage, "the device's camera scans the QR code and detects it is offline, it will queue into Hive's local storage a request to the database to update the order status to delivered." Once connectivity returns, the system automatically processes these queued updates.

## Conclusion

UniMarket delivers exceptional value to university students by solving real problems in academic commerce. Our implemented features, guided by data-driven business questions and supported by robust technical solutions, create a platform that is:

- **Cost-Effective**: Reducing academic expenses through peer-to-peer transactions  
- **Time-Saving**: Using AI and location-based features to streamline discovery  
- **Secure & Trustworthy**: Leveraging technology to build a reliable marketplace  
- **Resilient**: Working even in challenging connectivity environments  
- **Sustainable**: Creating revenue that ensures long-term platform viability

The data collected through our analytics pipeline validates our approach and guides continuous improvement of our value proposition to university students.

# 2. Implemented Views & Features

## Sprint 2

### Flutter

#### **1. Sensor: QR Camera**  
The application integrates a **QR code scanner** using the device's camera. This feature enables quick access to product details, allowing users to scan QR codes instead of manually searching for items. (More on that ahead). 

<img src="https://github.com/user-attachments/assets/eeb63781-6d33-4d65-abf2-40e072e2eca1" alt="QR Camera Scanner Screenshot" width="300" height="auto">

#### **2. Type 2 Question related Feature: Product Preferences in Home Screen**  
Users can refine their browsing experience with **custom recommendations** based on their interests. These filters applied automatically to their home screen ensure that products shown are tailored to individual preferences like their major, improving usability and engagement. 

<img src="https://github.com/user-attachments/assets/fa8997c6-3ec5-4666-95a7-17c7ec191ea6" alt="Product Preferences Screenshot" width="300" height="auto">

#### **3. Context-Aware Feature: Bluetooth Proximity**  
The app leverages **Bluetooth connectivity** to detect nearby users to securely complete transactions with the QR only if the users are in proximity.

https://github.com/user-attachments/assets/953733e9-074d-4268-a94a-3bc1c9a414a2

#### **4. Smart Feature: Wishlist Activity Notifications**  
Users receive **notifications** when items in their wishlist are not available. This helps them stay informed about demand changes, ensuring they don’t miss out on popular products.  

<img src="https://github.com/user-attachments/assets/f1c6731d-179e-4248-aa5d-9e6039b6b870" width="400" height="auto">

#### **5. Authentication**  
A secure authentication system is already implemented, allowing users to **sign in, register, and manage their accounts** within the platform.  

<img width="350" alt="Captura de pantalla 2025-03-19 a la(s) 4 23 02 p m" src="https://github.com/user-attachments/assets/dd0bcd23-6311-411c-9058-0be310e3ed66" />


#### **6. External Services: In-App Messaging**  
The app integrates **Firebase In-App Messaging**, enabling intelligent communication through campaigns. This answers a Type 2 question about reviews.

<img width="390" alt="Captura de pantalla 2025-03-19 a la(s) 4 20 39 p m" src="https://github.com/user-attachments/assets/8181f0dd-df3b-490f-b203-9178bda79e62" />


#### **7. Mini Feature: Fake Payment System**  
A simulated **payment system** allows users to complete transactions within the app **without real monetary transactions**. This is useful for testing, UI demonstration, and non-monetary exchanges.

<img width="496" alt="Captura de pantalla 2025-03-19 a la(s) 4 28 19 p m" src="https://github.com/user-attachments/assets/06c6da6b-68ea-4db4-8637-5810207c5b52" />

#### **8. Onboarding Screen**  
The **onboarding screen** introduces new users to the core functionalities of UniMarket. It provides an overview of how to **search, offer, and purchase** items, ensuring a smooth first-time experience.  

https://github.com/user-attachments/assets/88b81ab8-88db-4c82-991a-abc78d50208f

#### **9. Extra: Splash Screen**  
A **splash screen** enhances the app’s branding while **loading essential resources** before the main interface appears. It ensures a polished and professional user experience.  

https://github.com/user-attachments/assets/7f9e316f-bb1a-4e2f-932a-52370724fe78

#### **10. Find and Offer Screen**  
This screen allows users to either **search for products** (Find) or **list items for sale or exchange** (Offer). It serves as the core interface for browsing and offering items within UniMarket.  

<img width="375" alt="Image" src="https://github.com/user-attachments/assets/fb2e8176-4d06-4785-afc8-a9e2679dd9cd" />

**For submitting a "find":**

<img width="394" alt="Image" src="https://github.com/user-attachments/assets/ba614951-5b2c-408f-80b5-a3090cc1808a" />

**For submitting an "offer":**

<img width="393" alt="Image" src="https://github.com/user-attachments/assets/25a2bc19-9faa-40fc-8e2f-14d2f0c100a5" />

**For reviewing the offers of a "find":**

<img width="398" alt="Image" src="https://github.com/user-attachments/assets/18d82562-e276-4ed8-8884-0e152978b40d" />

#### **11. Order Tracking Screen**  
Users can **track the status of their orders** in real-time, ensuring they stay informed about purchases and deliveries.  

**For the buyer:**

<img width="348" alt="Image" src="https://github.com/user-attachments/assets/a1f0977c-abd7-4167-83b1-5932d243d520" />

<img width="370" alt="Image" src="https://github.com/user-attachments/assets/8d09af6f-05cc-470d-ae42-fdd0c8be1aac" />

**For the seller:**

<img width="359" alt="Image" src="https://github.com/user-attachments/assets/c64bd1a7-1290-4e8f-838b-b5fde28b2855" />

#### **12. Upload Product**
Users can upload a product with smart fetching of the majors and classes.

https://github.com/user-attachments/assets/d8136678-d43c-4ea1-8d0b-00a0a7965712

#### **13. Edit user profile** 
Users can edit their profile

<img width="359" alt="Profile editing" src="https://github.com/user-attachments/assets/78f56961-e224-4b99-b93b-50294f847faf" />

#### 18. **DEMO**

https://github.com/user-attachments/assets/f01b4dbe-edd2-4e64-a52a-50951fb533d2


### Kotlin

#### **1. Sensor Feature:** 

Users can refresh products with the tip which is about shaking their devices and the refresh feature completes.

https://github.com/user-attachments/assets/d3de6123-f192-401b-8ac5-f0f657484920

- Updates or improvements: This feature did not had improvements, it was correctly implemented

#### **2. Type 2 Related Feature:** 

Users can importe their exploring experiences with recommendations where the app makes filters to each user's interests like their major and ensure all the products are shown according to that criteria, improving general user experience even in the main menu.

<img src="https://github.com/user-attachments/assets/b2d2984e-99f5-404f-a713-d8e82a38ac3d" width="400" height="auto">

- Updates or improvements: Implementing the filters based on the major of each student on the Explore Screen

#### **3. Context-Aware Feature:** 

The app provides the possibility of a seller using a QR code and the buyer can scan that of a specific product and it will scan it

##### Validate delivery (Seller)

https://github.com/user-attachments/assets/544bcac8-2d3f-43b6-8caf-7f7403d73636

##### Receive & Validate (Buyer)

https://github.com/user-attachments/assets/3967cde5-5887-4c08-8835-c20ec0feb08c

- Updates or improvements: Implementing an actual context-aware feature which focuses on the state of the context of the orders

#### **4. Smart Feature:** 

When the user enters a screen, they will see an important announcement regarding what has happened to their desired products. For example, this will notify the user that one of the items on their wish list is not available anymore

https://github.com/user-attachments/assets/7b305e89-771c-4726-8cb0-3e71460a5989

<img src="https://github.com/user-attachments/assets/0ad40c9c-6512-4f05-ae6b-dd9c567e1bb3" width="400" height="auto">

- Updates or improvements: Implementing an actual smart feature which notifies an user when a product is not available anymore based on the status of each product in firebase

#### **5. Authentication Feature:** 

This feature gives the option of registration and login into the app

- Updates or improvements: This feature did not had improvements, it was correctly implemented

- Registration Process

https://github.com/user-attachments/assets/d4e60dcd-f000-4300-9e0c-638a02ec78cd

- Updates or improvements: This feature did not had improvements, it was correctly implemented

- Login Process

https://github.com/user-attachments/assets/ecb4aaeb-ebe2-44e2-a566-fe0eda8d3ee4

- Updates or improvements: This feature did not had improvements, it was correctly implemented

#### **6. External Services Feature:** 

The app integrates Firebase In-App Messaging, enabling intelligent communication through campaigns. 

This feature has access into other applications like the gallery of the device and when the product is created a banner appears

https://github.com/user-attachments/assets/cff8399f-5793-479f-8d9c-6e816ce79c8a

- Updates or improvements: This feature did not had improvements, it was correctly implemented

#### **7. Onboarding Screen:** 

This screen welcomes the users on the App with the possibility of skipping or not the intro

https://github.com/user-attachments/assets/e1a4e1a4-a204-48cd-b86c-d25cc78a8aef

- Updates or improvements: This feature did not had improvements, it was correctly implemented

#### **8. Find And Offer Screen:** 

This screen allows users to quickly find for products they want or offer products they no longer need, offering greater exploration, accessibility and options to UniMarket users.

https://github.com/user-attachments/assets/29deb90a-2635-4a1c-b0d6-299181dfbfbe

- Updates or improvements: This feature had improvements in terms of navigation and add a "new find" with a correct integration on firebase

**General architecture**

UI (Jetpack Compose)

Dropdown state, form fields, image picker.

Collects events from the ViewModel via StateFlow / SharedFlow.

ViewModel (ExploreViewModel)

Exposes flows for products, loading state, and image uploads.

Orchestrates the publishing process:

Calls repo.uploadImage(uri) → inserts PENDING into image_cache.

Upon receiving SUCCESS, builds a Product and calls publishProduct().

Sends UIEvents for snackbars and navigation.

Repository (UniMarketRepository)
Responsible for:

Interacting with Firestore/Storage.

Managing Room (DAOs).

Inserting operations into pending_op or image_cache.

WorkManager (SyncWorker)
Consumes pending_op to synchronize in the background.

## Sprint 3

### Flutter

#### 1. LiDAR-Based Measurement Mode  
Allows users to take precise product measurements using the device’s built-in LiDAR sensor before uploading product data.

https://github.com/user-attachments/assets/206c183c-ccb7-4dec-b647-c12791a151cd

- **Mode:** Measurement  
- **Technology:** LiDAR (Light Detection and Ranging)  
- **Functionality:**  
  When the measurement mode is activated, users can select specific points on the product to obtain real-time dimensions with high accuracy. In the screenshot example, the following measurements were captured:
  - **Top width:** 4.38 cm  
  - **Height:** 22.11 cm  
  - **Bottom width:** 6.00 cm

- **Follow-up Flow:**  
  After capturing the measurements, the system automatically transitions to the **Upload Product** screen. The measured dimensions are then pre-filled into the product upload form, reducing manual input and increasing data accuracy.

- **Updates or Improvements:**  
  This feature was correctly implemented and has not required any updates since its integration.

#### 2. Smart feature: AI-Powered Product Search with Algolia

<img width="425" alt="Captura de pantalla 2025-04-25 a la(s) 11 06 33 p m" src="https://github.com/user-attachments/assets/4781e778-02fe-442a-825b-4d0629ba41fa" />


- **What it does:**  
  Enables users to perform **instant, intelligent search** for products using Algolia’s AI Search engine. This allows highly responsive and relevant product discovery as users type.

- **Implementation:**  
  Products are **indexed into Algolia** via their API. Each time a new product is added or updated in the app’s backend, it’s synced to Algolia’s database using a custom service. On the frontend, as users enter search terms, Algolia’s instant search API returns results with ranking, typo tolerance, and contextual relevance.


<img width="600" alt="Captura de pantalla 2025-04-25 a la(s) 11 08 32 p m" src="https://github.com/user-attachments/assets/a8f5d9c5-9d05-457c-a59e-7bf7992a700a" />

- **Benefits:**  
  - Lightning-fast search with no backend query delays  
  - More relevant results thanks to Algolia’s built-in ranking and AI  
  - Improved user experience, especially in large catalogs

- **Technical Notes:**  
  - Indexed fields include title, category, price, description, and image URL  
  - Local caching is implemented to reduce repeated API calls (more on that later)

- **Impact:**  
  This feature enhances product discoverability and increases conversion by helping users find exactly what they need — faster and smarter.

#### 3. Location based "finds" recommendations

- **What it does:**
This feature recommends relevant "Finds" based on the user's current location within the university campus. Depending on the closest building detected, the system suggests finds associated with typical categories from that area. For example, if the user is near the Mario Laserna building, it recommends finds related to technology and engineering items.

- **User benefit:**
It personalizes the shopping experience, making it faster and more intuitive for users to discover items that match their current academic or professional environment.

- **Why it matters:**
Students and staff often look for items relevant to their field of study or work. By tailoring recommendations based on physical location, it increases engagement, satisfaction, and the chances of faster item turnover.

- **Flow:**

Triggered automatically when a user enters the "Find & Offer" section.

Displays a special section titled “Finds Nearby (e.g., ML Building)” depending on the user's detected location.

Clicking on any suggested find leads directly to the item’s detail page for easy viewing and action.

- **Impact:**
Boosts discoverability of relevant items, encourages more dynamic interactions within the marketplace, and creates a more connected campus community around the Unimarket.

<img width="323" alt="Captura de pantalla 2025-04-26 a la(s) 1 58 36 a  m" src="https://github.com/user-attachments/assets/77ddc457-2805-4292-920d-c0fa88ab0072" />

#### 4. Voice-powered "Finds" creation

- **What it does:**  

This feature allows users to create a "Find" by simply speaking, without needing to type. Through voice-to-text conversion, the spoken information is automatically transcribed and filled into the relevant fields of the offer, enabling faster and more convenient posting, especially for urgent needs.

- **User benefit:**  

It dramatically reduces the time and effort needed to post a find, especially when the user is in a hurry or on the go. It also makes the platform more accessible and fluid by removing the need to manually open the keyboard.

- **Why it matters:**  

Users may urgently need an item and delays in posting can cost them valuable time. By streamlining the process with voice input, the marketplace becomes more agile and user-friendly, encouraging more real-time interactions.

- **Flow:**

User navigates to the "Find & Offer" section.  

Taps the "New Find" button to create a new find.  

Uses the microphone button to dictate the find details directly.  

The system transcribes the audio to text and automatically fills the fields — no keyboard interaction required.

- **Impact:**  

Accelerates find creation, improves accessibility, encourages more active posting, and supports urgent needs in a fast-paced campus environment.

<img width="272" alt="Captura de pantalla 2025-04-26 a la(s) 2 03 58 a  m" src="https://github.com/user-attachments/assets/f96124f4-7a03-426d-b1a6-574ef805a0bc" />

<img width="272" alt="Captura de pantalla 2025-04-26 a la(s) 2 04 29 a  m" src="https://github.com/user-attachments/assets/9bff96ec-92fa-4fa9-9d36-fceade86fde0" />

<img width="272" alt="Captura de pantalla 2025-04-26 a la(s) 2 05 03 a  m" src="https://github.com/user-attachments/assets/505940a4-5297-42c1-a34e-84e7da2b8ba2" />


#### 5 Gallery upload for "offer" creation

- **What it does:**  

This feature allows users to upload images directly from their phone’s gallery when creating an offer. Upon tapping the “Offer” button and selecting the image upload option, users can choose one or more photos from their device to visually showcase the item they’re offering.

- **User benefit:**  

Adding images makes offers more attractive and trustworthy, helping users better present their items and increasing the likelihood of faster and successful exchanges.

- **Why it matters:**  

Speed is essential when posting offers, especially in time-sensitive situations. This feature eliminates unnecessary steps and encourages quick, high-quality postings. Visual context also boosts trust and engagement, as items with photos attract more attention and feel more reliable.

- **Flow:**

User goes to the "Find & Offer" section.

Taps the "Offer" button to create a new offer.

Selects the option to upload an image.

Chooses one or more pictures from their device’s gallery, which are then attached to the offer automatically.

- **Impact:**  

Enhances the visual appeal and credibility of offers, streamlines the posting experience, and boosts user engagement—ultimately increasing the chances of successful item exchanges within the Unimarket. By making the process faster and more intuitive, it also encourages more users to participate actively in the platform.

<img width="276" alt="Captura de pantalla 2025-04-26 a la(s) 2 14 43 a  m" src="https://github.com/user-attachments/assets/339837b3-a861-42b6-a60b-5515025e3b89" />

<img width="276" alt="Captura de pantalla 2025-04-26 a la(s) 2 16 16 a  m" src="https://github.com/user-attachments/assets/13a94aff-f866-45b6-b70f-61b236359bd3" />

<img width="276" alt="Captura de pantalla 2025-04-26 a la(s) 2 16 41 a  m" src="https://github.com/user-attachments/assets/9dcd94d2-d4db-4b15-9626-6b4e73651dfa" />

### Kotlin

#### **1. Publish New Find**
Allows users to publish a new request about finding something a student needs

https://github.com/user-attachments/assets/5341b2dd-878b-45e2-afe9-25f1fd8c50d3

#### **2. Publish new product Feature:** 

This feature allows to each user to publish a product to the app

https://github.com/user-attachments/assets/9707e68c-0daa-4c15-b38e-a28fedba8666

#### **3. Verify Delivery:** 

This feature allows the user to confirm if the transaction is succesful after buying a product

#### **4. List Products:** 

This feature organizes the products based on the interests of each user apliccating criteria like de major or labels

#### **5. List Finds and Offers**

This feature filters the finds depending on the major of each student

<img src="https://github.com/user-attachments/assets/b8cb1687-ab35-4721-9814-cf2f47d46d6a" width="500"/>


## Sprint 4

### Flutter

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


### Flutter

#### **1. New Feature with local storage strategy | Show Offer detail:** 

- **What it does:**

This feature allows users to view the details of an offer and ensures that the offer's information is saved locally using SharedPreferences. When a user selects an offer, the app navigates to the OfferDetailsScreen to display the offer's details. If the user is offline, the app retrieves the last selected offer's details from local storage and displays them.

- **User benefit:**

Users can access offer details even when they are offline, ensuring a seamless experience regardless of connectivity. This is particularly useful in areas with poor internet access or when users want to revisit previously viewed offers.

- **Why it matters:**

Offline functionality is critical for maintaining a reliable and user-friendly experience. By saving offer details locally, users can continue to interact with the app without interruptions, increasing trust and satisfaction with the platform.

- **Flow:**

1. User navigates to the "Find & Offer" section and views a list of offers.
2. Taps on an offer to view its details.
3. If the device is online:
4. The app saves the offer details in SharedPreferences.
5. The app navigates to the OfferDetailsScreen with real-time data.
6. If the device is offline:
7. The app retrieves the last saved offer details from SharedPreferences.
8. If data is available, the app navigates to the OfferDetailsScreen with cached data.
9. If no data is available, the app displays an error message indicating that the details cannot be loaded offline.

-**Impact:**

This feature enhances the app's reliability and usability by providing offline access to offer details. It ensures that users can continue to interact with the app even without an internet connection, improving user retention and satisfaction. By saving offer details locally, the app also reduces dependency on real-time data fetching, making it more efficient and responsive.

<img width="250" alt="Captura de pantalla 2025-05-23 a la(s) 11 42 39 a  m" src="https://github.com/user-attachments/assets/ad5c517d-3a74-4910-be2f-ea89ab8caa59" />

<img width="250" alt="Captura de pantalla 2025-05-23 a la(s) 11 43 15 a  m" src="https://github.com/user-attachments/assets/a6d3e67c-f1c6-4e18-b774-e91b69529fcd" />




### Kotlin

- **On-demand review sync**  
  The `MyUserReviewsViewModel` calls `repo.syncRemoteReviewsFor(me)` when “My Reviews” loads, pulling the user’s reviews from Firestore into Room.

- **Show latest 10 reviews**  
  We use  
```kotlin
observeLatestReviewsFor(me, limit = 10)
```
to display only the ten most recent reviews in the list.

<img src="https://github.com/user-attachments/assets/998c9b44-99ef-4edb-b4a2-acc23a6152a5" width="500"/>


- **Deferred review posting**

New reviews are inserted locally with `status = "PENDING"` and enqueued as `PendingOpEntity`. A `WorkManager` task watches network connectivity and sends them to Firestore, then updates `status` to `"SENT"`.

<img src="https://github.com/user-attachments/assets/ca723edf-1916-4716-b9f9-833494e19092" width="500"/>

- **Average rating & total count**

Two DAO queries (`AVG(rating)` and `COUNT(*)`) are combined into a `Flow<RatingStats>` so the profile screen shows the user’s overall star average and review count.

<img src="https://github.com/user-attachments/assets/a12f0fcd-5e78-4e92-93d9-e7a68fa2f14b" width="500"/>

- **Room as single source of truth**

Defined `UserReviewEntity` and DAOs (`observeForUser`, `observeLatestReviewsFor`, `averageRatingFor`, `countReviewsFor`, `clearSentReviewsFor`, etc.) to manage all review data locally.

- **Jetpack Compose UI**

 **MyUserReviewsScreen:** `LazyColumn` with per-item date formatting (`dd/MM/yyyy`) and Unicode stars.

 **ProfileScreen:** displays avatar, name, email, and the reactive average rating + count.

- **Kotlin Coroutines & StateFlow**

 Repository operations run on `ioDispatcher` via `withContext`.

 ViewModels convert `Flow` inputs to `StateFlow` with `stateIn(viewModelScope, …)` for UI observation.

- **WorkManager for pending ops**

A custom `SyncWorker` retries pending review uploads automatically when the network becomes available.

- **Hilt dependency injection**

ViewModels (`MyUserReviewsViewModel`, `ProfileViewModel`) receive `UniMarketRepository`, `FirebaseAuth`, Firestore and Storage instances via constructor injection.

- **Clean architecture layers**

 **Repository:** orchestrates Room, Firestore, Storage and sync logic.

 **ViewModel:** exposes all UI state as `StateFlow`.

 **UI:** consumes state and triggers events (profile picture update, QR validation, navigation).

- **RecentViewed feature**  
  The `ExploreScreen.kt` and `ExploreViewModel.kt` have a new function to register all recent viewed products at the top of the screen and when a product is opened the app it is shown in the rist square of that section as shown in the video, the caching strategy is also implemented here with the help of `ProductDao.kt` and `ProductEntity.kt`

https://github.com/user-attachments/assets/19e351c4-0206-40fc-b51a-a83ebec3bf84


# 3. Micro-Optimization Strategies

### Flutter

## 3.1 Optimizing SQLite Initialization with Database Transactions

**Before:**
```dart
// In database_helper.dart
Future<Database> _initDatabase() async {
  final dbPath = await getDatabasesPath(); // Ruta del directorio de bases de datos
  return openDatabase(
    join(dbPath, 'offers.db'), // Nombre y ubicación del archivo
    onCreate: (db, version) async {
      // Crear tabla 'users'
      await db.execute('''
        CREATE TABLE users (
          id INTEGER PRIMARY KEY AUTOINCREMENT,
          username TEXT NOT NULL
        )
      ''');
      // Crear tabla 'finds'
      await db.execute('''
        CREATE TABLE finds (
          id TEXT PRIMARY KEY,
          description TEXT NOT NULL
        )
      ''');
      // Crear tabla 'offers' con claves foráneas a 'finds' y 'users'
      await db.execute('''
        CREATE TABLE offers (
          id INTEGER PRIMARY KEY AUTOINCREMENT,
          findId TEXT NOT NULL,
          userId TEXT NOT NULL,
          description TEXT NOT NULL,
          price INTEGER NOT NULL,
          image TEXT,
          FOREIGN KEY (findId) REFERENCES finds (id),
          FOREIGN KEY (userId) REFERENCES users (id)
        )
      ''');
    },
    version: 1,
  );
}
```

**After:**
```dart
// In database_helper.dart
Future<Database> _initDatabase() async {
  final dbPath = await getDatabasesPath(); // Ruta del directorio de bases de datos
  return openDatabase(
    join(dbPath, 'offers.db'), // Nombre y ubicación del archivo
    onCreate: (db, version) async {
      // Use transaction for better performance when creating multiple tables
      await db.transaction((txn) async {
        // Crear tabla 'users'
        await txn.execute('''
          CREATE TABLE users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT NOT NULL
          )
        ''');
        // Crear tabla 'finds'
        await txn.execute('''
          CREATE TABLE finds (
            id TEXT PRIMARY KEY,
            description TEXT NOT NULL
          )
        ''');
        // Crear tabla 'offers' con claves foráneas a 'finds' y 'users'
        await txn.execute('''
          CREATE TABLE offers (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            findId TEXT NOT NULL,
            userId TEXT NOT NULL,
            description TEXT NOT NULL,
            price INTEGER NOT NULL,
            image TEXT,
            FOREIGN KEY (findId) REFERENCES finds (id),
            FOREIGN KEY (userId) REFERENCES users (id)
          )
        ''');
      });
    },
    version: 1,
  );
}
```

**Justification:**
Using a database transaction for creating multiple tables improves performance by:
1. Reducing the number of separate I/O operations since multiple SQL statements are executed within a single transaction context
2. Ensuring atomicity - either all tables are created or none, preventing partial database creation
3. Reducing overhead by not committing changes until all operations are complete

# Analysis of Optimization: SQLite Transactions for Database Initialization

### Comparative Analysis
We used the flutter profiling tool for searching the initialization of the method by using the keyword sqflite in the search parameters, identifying the segment in yellow, then we applied the micro-optimization and compared them.

#### Image 1 (Before optimization)
<img width="1468" alt="Screenshot 2025-05-19 at 10 17 02 PM" src="https://github.com/user-attachments/assets/15a4c2fa-998c-43fe-810d-32041e82e584" />

- **Total execution time**: 3.155 seconds
- **SQLite operations**: Multiple fragmented operations observed (40, the ones in yellow)
- **Execution pattern**: Several short operations distributed over time

#### Image 2 (After optimization)
<img width="1484" alt="Screenshot 2025-05-19 at 10 18 48 PM" src="https://github.com/user-attachments/assets/7eca403c-6ec3-4e97-a550-df7b69fecb2d" />

- **Total execution time**: 1.340 seconds (67% reduction)
- **SQLite operations**: More consolidated, with less fragmentation (17, the ones in yellow)
- **Execution pattern**: More compact sequences of SQLite operations

### Observed Improvements

1. The total duration decreased from 3.155 to 1.340s, representing a **67%** improvement in execution time.

2. SQLite operations appear more grouped in Image 2, indicating they are being executed within a single transactional context, as proposed in the optimization.

3. The orange blocks represent individual function calls or operations in the flame chart. In Image 1, you can see these orange blocks are more numerous and scattered, showing fragmented database operations. Each of these blocks represents overhead and context switching between operations. In Image 2, there are fewer orange blocks that are more consolidated, which means less overhead from starting/stopping individual operations, fewer context switches between database operations, ore efficient resource utilization and a reduced total call stack depth.

This visual representation of the flame chart directly supports the conclusion that using transactions has significantly reduced the operational overhead by bundling multiple database operations into a single transactional context.
The reduction from 40 to 17 calls (a 57.5% reduction in call count) aligns well with the 67% improvement in execution time, demonstrating that the optimization is working exactly as intended by reducing both the number of operations and their total execution time.

### Conclusion

The improvement is especially valuable for the user experience during the first application launch or after clearing data, when the database must be initialized from scratch.

## 3.2 Optimizing Image Loading with Memory-Efficient Caching

### Description
This micro-optimization improves image loading performance in product listings by implementing an intelligent HTTP client that limits concurrent downloads, batches image loading operations, and implements efficient caching strategies. The optimization resulted in a 64.7% reduction in UI thread processing time.

### Implementation

#### Before Optimization

```dart
// In product_cache_service.dart
static final CacheManager productImageCacheManager = CacheManager(
  Config(
    'productImagesCache',
    stalePeriod: Duration(days: 7),   // images can be cached longer
    maxNrOfCacheObjects: 200,         // store more images
  ),
);

// Pre-cache images
await Future.wait(products.where((p) => p.imageUrls.isNotEmpty)
    .map((p) => _precacheImage(p.imageUrls.first)));

// Helper to precache an image
Future<void> _precacheImage(String? url) async {
  if (url == null || url.isEmpty) return;
  try {
    await productImageCacheManager.getSingleFile(url);
  } catch (e) {
    print("Error precaching image $url: $e");
    // If failed, we do nothing
  }
}
```

#### After Optimization

```dart
// Custom HTTP client to limit concurrent requests
class LoggingHttpClient extends http.BaseClient {
  final http.Client _client = http.Client();
  final int maxConcurrent;
  final Set<Uri> _inProgress = {};
  final List<_QueuedRequest> _queue = [];
  
  LoggingHttpClient({this.maxConcurrent = 4});
  
  @override
  Future<http.StreamedResponse> send(http.BaseRequest request) async {
    if (_inProgress.length >= maxConcurrent) {
      // Queue the request
      final completer = Completer<http.StreamedResponse>();
      _queue.add(_QueuedRequest(request, completer));
      return completer.future;
    }
    
    return _processSend(request);
  }
  
  Future<http.StreamedResponse> _processSend(http.BaseRequest request) async {
    _inProgress.add(request.url);
    try {
      return await _client.send(request);
    } finally {
      _inProgress.remove(request.url);
      // Process next queued request if any
      if (_queue.isNotEmpty) {
        final next = _queue.removeAt(0);
        next.completer.complete(_processSend(next.request));
      }
    }
  }
  
  @override
  void close() {
    _client.close();
    super.close();
  }
}

class _QueuedRequest {
  final http.BaseRequest request;
  final Completer<http.StreamedResponse> completer;
  
  _QueuedRequest(this.request, this.completer);
}

// In product_cache_service.dart
static final CacheManager productImageCacheManager = CacheManager(
  Config(
    'productImagesCache',
    stalePeriod: const Duration(days: 7),
    maxNrOfCacheObjects: 100,         // Reduced to save memory
    fileService: HttpFileService(      // Add custom HTTP client
      httpClient: LoggingHttpClient(maxConcurrent: 4), // Limit concurrent requests
    ),
  ),
);

// Improved pre-cache with prioritization and batching
Future<void> _precacheImages(List<ProductModel> products) async {
  // First filter for unique URLs to avoid duplicate requests
  final uniqueUrls = <String>{};
  final urlsToLoad = <String>[];
  
  for (final product in products) {
    if (product.imageUrls.isNotEmpty) {
      final url = product.imageUrls.first;
      if (url.isNotEmpty && !uniqueUrls.contains(url)) {
        uniqueUrls.add(url);
        urlsToLoad.add(url);
      }
    }
  }
  
  // Process in smaller batches to avoid memory spikes
  for (int i = 0; i < urlsToLoad.length; i += 5) {
    final end = (i + 5 < urlsToLoad.length) ? i + 5 : urlsToLoad.length;
    final batch = urlsToLoad.sublist(i, end);
    
    await Future.wait(batch.map((url) => _precacheImage(url)));
    // Add a small delay between batches
    if (end < urlsToLoad.length) {
      await Future.delayed(const Duration(milliseconds: 100));
    }
  }
}

// Updated precache method with file existence check
Future<void> _precacheImage(String url) async {
  if (url.isEmpty) return;
  
  try {
    // Check if file already exists in cache before downloading
    final fileInfo = await productImageCacheManager.getFileFromCache(url);
    if (fileInfo != null) {
      // Already cached
      return;
    }
    
    // Not in cache, download it
    await productImageCacheManager.getSingleFile(url)
        .timeout(const Duration(seconds: 5), onTimeout: () {
      throw TimeoutException('Image download timed out');
    });
  } catch (e) {
    print("Error precaching image $url: $e");
  }
}
```

### Technical Explanation

This optimization improves image loading in several important ways:

1. **Concurrent Download Limiting**: Restricts parallel downloads to 4 at a time, preventing network congestion and reducing memory pressure
2. **Request Queue Management**: Implements a FIFO queue for pending downloads rather than attempting all downloads simultaneously
3. **Timeout Handling**: Adds explicit timeouts to prevent the app from hanging on slow image downloads
4. **Memory Conservation**: Reduces the cache size from 200 to 100 images to minimize memory usage
5. **Batched Processing**: Loads images in small batches of 5 with delays between batches to prevent memory spikes
6. **Cache Validation**: Checks if images are already cached before attempting to download them again

### Performance Improvements

#### Before Optimization
![IMG_3524](https://github.com/user-attachments/assets/7a7629a4-2cd3-4bba-8f0b-6ba3d427bc1c)

- **UI Max Time:** 11.9 ms/frame
- **Raster Max Time:** 2.4 ms/frame
- **Average UI Time:** 1.1 ms/frame

#### After Optimization
![IMG_3525](https://github.com/user-attachments/assets/4195385e-cdb1-43d1-9123-b63ea189e88b)

- **UI Max Time:** 4.2 ms/frame (64.7% reduction)
- **Raster Max Time:** 2.7 ms/frame
- **Average UI Time:** 1.1 ms/frame

The most significant improvement is the reduction in maximum UI thread time from 11.9ms to 4.2ms, representing a 64.7% decrease in peak processing time. This directly translates to smoother scrolling and a more responsive interface when navigating through product listings.

### User Experience Benefits

1. **Smoother Scrolling**: Dramatically reduced UI jank when navigating through image-heavy screens
2. **More Responsive Interface**: The UI remains responsive even when loading multiple images simultaneously
3. **Reduced Battery Consumption**: More efficient image loading leads to lower CPU usage and extended battery life
4. **Consistent Performance**: The optimization maintains performance consistency even under heavy load
5. **Improved Offline Experience**: Better caching strategies enhance the app's usability in low-connectivity scenarios

### Testing and Validation

The optimization was tested by profiling the ExploreScreen during rapid scrolling through product listings before and after implementation. The UI thread utilization patterns clearly show the elimination of processing spikes after the optimization, confirming the effectiveness of the approach.

## 3.3 Optimizing widget rebuilds in Order screen

The following micro-optimizations were implemented to enhance performance and minimize unnecessary widget rebuilds. These improvements focused on the use of const, the optimization of FutureBuilder, reducing rebuilds in CupertinoSegmentedControl, and reviewing the price formatting logic.

### Technical Explanation

**1. Use of const**

- Before:

```dart

Text(
  "Orders",
  style: TextStyle(fontWeight: FontWeight.bold),
),

```

Widgets like Text were not declared as const, leading to unnecessary rebuilds.

- After

```dart

const Text(
  "Orders",
  style: TextStyle(fontWeight: FontWeight.bold),
),

```
Added const to static widgets such as Text.
This prevents unnecessary widget rebuilds and improves performance.

**2. FutureBuilder Optimization:**

- Before:

```dart

FutureBuilder<File?>(
  future: _loadCachedImage(product["image"]),
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return CupertinoActivityIndicator();
    } else if (snapshot.hasError || snapshot.data == null) {
      return SvgPicture.asset(
        "assets/svgs/ImagePlaceHolder.svg",
        width: 100,
        height: 100,
        fit: BoxFit.cover,
      );
    } else {
      return Image.file(
        snapshot.data!,
        width: 100,
        height: 100,
        fit: BoxFit.cover,
      );
    }
  },
),

```

- After:

```dart
FutureBuilder<File?>(
  future: _loadCachedImage(product["image"]),
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return const CupertinoActivityIndicator();
    } else if (snapshot.hasError || snapshot.data == null) {
      return const SvgPicture.asset(
        "assets/svgs/ImagePlaceHolder.svg",
        width: 100,
        height: 100,
        fit: BoxFit.cover,
      );
    } else {
      return Image.file(
        snapshot.data!,
        width: 100,
        height: 100,
        fit: BoxFit.cover,
      );
    }
  },
),

```


Static widgets like CupertinoActivityIndicator and SvgPicture.asset were not declared as const. const was added to these widgets. This reduced unnecessary rebuilds within the FutureBuilder.

**3. Reduction of Rebuilds**

- Before:

```dart

CupertinoSegmentedControl<int>(
  groupValue: _selectedTab,
  onValueChanged: (int newIndex) {
    setState(() {
      _selectedTab = newIndex;
    });
  },
  children: {
    0: Text("History"),
    1: Text("Buying"),
    2: Text("Selling"),
  },
),

```

- After:

```dart

CupertinoSegmentedControl<int>(
  groupValue: _selectedTab,
  onValueChanged: (int newIndex) {
    setState(() {
      _selectedTab = newIndex;
    });
  },
  children: {
    0: const Text("History"),
    1: const Text("Buying"),
    2: const Text("Selling"),
  },
),

```

Added const to text widgets within the CupertinoSegmentedControl. Avoids unnecessary rebuilds of the segmented control’s content.


### 1. Observed Changes in Widget Rebuilds

The widget rebuild behavior was evaluated using **Flutter DevTools**, both before and after applying the micro-optimizations. The following changes were observed:

### Before Optimizations
- **Text:** Frequent rebuilds detected across multiple lines, such as `orders_screen.dart:411`, with a total of 692 rebuilds.
- **CupertinoSegmentedControl:** Rebuilt 190 times, often due to `setState` calls.
- **FutureBuilder:** Triggered numerous rebuilds, primarily related to image loading logic.


In the following images, the performance analysis of the OrdersScreen widget rendering is displayed using Flutter DevTools. Key observations include:

- Widget Rebuilds: The table shows the count of widget rebuilds for each frame.

- Performance Metrics: The flame chart at the top highlights the frame times for UI and raster layers. Most frames are rendered within acceptable limits, but there are occasional spikes (e.g., at frame 2530), indicating potential performance bottlenecks.

**Results before optimization:**

![image](https://github.com/user-attachments/assets/4c2bdffe-ed61-4ef2-b69e-4811018c071c)

![image](https://github.com/user-attachments/assets/ce9e0f0e-c70d-448b-b8a9-c830cef90183)

![image](https://github.com/user-attachments/assets/26122343-cdfc-42a0-9324-00ae16ceed30)


### After Optimizations
- **Text:** Rebuilds decreased significantly in specific lines like `orders_screen.dart:409`, `orders_screen.dart:404`, and others, with fewer redundant updates.
- **CupertinoSegmentedControl:** Now rebuilt 155 times, indicating a reduction compared to the previous 190.
- **FutureBuilder:** The number of rebuilds related to image loading also dropped, reflecting improvements in state handling and widget reuse.

In the following images, the performance analysis of the OrdersScreen widget rendering is displayed using Flutter DevTools. Key observations include:

- Widget Rebuilds: The table shows the count of widget rebuilds for each frame.

- Performance Metrics: The flame chart at the top highlights the frame times for UI and raster layers. Most frames are rendered within acceptable limits, but there are occasional spikes (e.g., at frame 2530), indicating potential performance bottlenecks.

**Results after optimization:**

![image](https://github.com/user-attachments/assets/52b42fe9-2f5c-42d8-8265-e0aad6f2d1a0)

![image](https://github.com/user-attachments/assets/0184f595-90c2-4c30-b515-343ee899d21f)

![image](https://github.com/user-attachments/assets/972fc60c-b8aa-438d-8fab-85ccb7449a3a)


2. Indicators of Improvement

- **Reduced Total Rebuilds:**  
  Core widgets such as `Text` and `CupertinoSegmentedControl` showed a clear reduction in total rebuilds after introducing optimizations like `const` declarations.

- **Improved Rebuild Distribution:**  
  Rebuilds are now more evenly distributed across the widget tree, suggesting a better-structured and more maintainable UI.

- **More Efficient Image Loading:**  
  Optimizations to caching mechanisms and widget immutability have minimized unnecessary rebuilds in `FutureBuilder`.


3. Data Analysis

**Text:**  
- Before: High rebuild frequency across many lines.  
- After: More localized and infrequent rebuilds due to the consistent use of `const`.

**CupertinoSegmentedControl:**  
- Before: 190 rebuilds.  
- After: 155 rebuilds.  
- Observation: The use of `const` for internal labels helped reduce rebuild triggers from state updates.

**FutureBuilder:**  
- Before: Frequent rebuilds during image fetch operations.  
- After: Fewer rebuilds due to improved caching logic and widget stability.


4. Conclusion

Performance analysis conducted with **Flutter DevTools** confirms that the applied micro-optimizations contributed to a more efficient widget tree. Reducing unnecessary rebuilds especially in `Text`, `CupertinoSegmentedControl`, and `FutureBuilder`—led to a more responsive and smoother user experience, particularly when interacting with the orders screen and navigating to order detail views.

---

## Kotlin

## 3.1: Detailed profiler, memory and overdrawing information of the screens before micro-optimizations

Here, we will show the four main screens of Kotlin app and its performance

---

### Orders Screen

#### Performance before optimization:

<img src="https://github.com/user-attachments/assets/4ffcec95-fdb9-4e57-89f2-1b794852fb4a" width="1500"/>

Here is the result of the performance of Orders Screen with some interactions like refreshing the view, entering into OrderDetail en exploring the sections between "History", "Buying" and "Selling". The GPU use is located approximately at 75% according to the dashed line shown in the photo, many small spikes appeared in the running like a "mountain range" in some sections and a specific time interval has a high spike.

This view presented 141 threads in total.

#### Performance running bars before optimization:

<img src="https://github.com/user-attachments/assets/4f854532-3393-41d0-a365-97211191b1f7" width="500"/>

When the is rendering view is activated in this view, some bars are shown with a very high spikes in some specific moments, the red areas in the bars which indicate overload remain constant during the entry of this view.


#### Memory Use before optimization:

<img src="https://github.com/user-attachments/assets/69484b88-5a2c-48ba-a9eb-7114cb601719" width="1500"/>

The total use of memory remains stable with an approximate of 269,8 MB, as shown in thegraph of four colors.

The graph is generally flat without steep spikes with drops or lifts, indicating an efficient and stable memory use during this specific screen, the use of memory in general is:

- Others: 38,6 MB
- Code: 123,5 MB
- Stack: 5,5 MB
- Graphics: 52,7 MB
- Native: 26,7 MB
- Java: 22,8 MB
- Total: 269,8 MB

Meanwhile, the moment with most memory use presented this memory use:

- Others: 38,4 MB
- Code: 123,5 MB
- Stack: 5,6 MB
- Graphics: 51,4 MB
- Native: 44,2 MB
- Java: 28,5 MB
- Total: 269,8 MB

#### Overdrawing before optimization:

<img src="https://github.com/user-attachments/assets/058ba996-c002-44b7-9e0f-4c957315f681" width="500"/>

This screen presents alarming levels of overdrawing before the optimization, showing red areas everywhere from the explore banner in the top, the order list and the botton navigation bar.

---

### Find And Offer Screen

#### Performance before optimization:

<img src="https://github.com/user-attachments/assets/4c439635-1a1c-4f57-ae83-afb930569886" width="1500"/>

Here is the result of the performance of Find And Offer Screen with some interactions like refreshing the view, entering into sections like "Find detail", the "Offer detail" and entering to "New find" located at the top of the screen. The GPU use is located approximately at 90% according to the dashed line shown in the photo, many small spikes at the beginning in some sections.

This view presented 156 threads in total.

#### Performance running bars before optimization:

<img src="https://github.com/user-attachments/assets/300f09e9-48d5-44c3-923e-f210b95973a9" width="500"/>

When the is rendering view is activated in this view, a bar is shown with a very high spike in a very specific moment, the red areas in the bars which indicate overload remain constant during the entry of this view except at some point where the read area had a massive increase as shown in the photo.


#### Memory Use before optimization:

<img src="https://github.com/user-attachments/assets/a7d40b7c-8d7c-4201-a620-49e2542e9bcc" width="1500"/>

The total use of memory remains stable with an approximate of 270 MB, as shown in thegraph of four colors.

The graph is generally flat without steep spikes with drops or lifts with only small spikes at some points, indicating an efficient and stable memory use during this specific screen, the use of memory in general is:

- Others: 40,6 MB
- Code: 108,1 MB
- Stack: 5,3 MB
- Graphics: 60,1 MB
- Native: 28,4 MB
- Java: 27,6 MB
- Total: 270 MB

Meanwhile, the moment with most memory use presented this memory use:

- Others: 41,2 MB
- Code: 108,1 MB
- Stack: 5,3 MB
- Graphics: 58,9 MB
- Native: 47,6 MB
- Java: 29,6 MB
- Total: 290,7 MB

#### Overdrawing before optimization:

<img src="https://github.com/user-attachments/assets/5ac093fc-e19a-40b6-b0df-e55212f07b59" width="500"/>

This screen presents alarming levels of overdrawing before the optimization, showing red areas everywhere from the "New find" button, reaload button and search button in the top, the "All", "From your major" and "Selling out" sections in the find lists and the botton navigation bar.

---

### Explore Screen

#### Performance before optimization:

<img src="https://github.com/user-attachments/assets/e133b810-77a8-4ba3-810b-13e5a8f50349" width="1500"/>

Here is the result of the performance of Explore Screen with some interactions like entering into the en exploring sections like scrolling and entering into "Product detail" and entering to "Publish new products" located at the bottom right of the screen. The GPU use is located approximately at 80% according to the dashed line shown in the photo and not steep spikes were presented, only small spikes next to each other in the middle of the running

This view presented 135 threads in total.

#### Performance running bars before optimization:

<img src="https://github.com/user-attachments/assets/f2a4058d-298c-4aa6-949a-9ec11b707578" width="500"/>

When the is rendering view is activated in this view, some bars are shown with a very high spikes in a specific time interval in the end, the red areas in the bars which indicate overload remain constant during the entry of this view except at some point where the read area had a massive increase as shown in the photo.


#### Memory Use before optimization:

<img src="https://github.com/user-attachments/assets/17229522-df0a-4b8c-adf0-9bf92ad4f1d8" width="1500"/>

The total use of memory remains stable with an approximate of 260,7 MB, as shown in thegraph of four colors.

The graph is generally flat at the end without steep spikes with drops or lifts with only small spikes at some points and at the beginning, indicating an efficient and stable memory use during this specific screen, the use of memory in general is:

- Others: 42,6 MB
- Code: 109,7 MB
- Stack: 4,8 MB
- Graphics: 55,8 MB
- Native: 27,7 MB
- Java: 20,1 MB
- Total: 260,7 MB

Meanwhile, the moment with most memory use presented this memory use:

- Others: 41,6 MB
- Code: 109,6 MB
- Stack: 4,8 MB
- Graphics: 55,8 MB
- Native: 31,1 MB
- Java: 28,7 MB
- Total: 271,5 MB

#### Overdrawing before optimization:

<img src="https://github.com/user-attachments/assets/6a70dede-1052-4a44-800b-10b84f9a85bf" width="500"/>

This screen presents alarming levels of overdrawing before the optimization, showing red areas everywhere from the publish product button, the products and the heart botton which adds the product on the wishlist in the top right sections in the explore.

---

### Profile Screen

#### Performance before optimization:

<img src="https://github.com/user-attachments/assets/7b5678f6-a7cb-477f-a1bf-f68393bafefa" width="1500"/>

Here is the result of the performance of Profile Screen with some interactions like entering into the en exploring sections like entering into the "Wishlist", "Edit Profile", "Validate delivery" and "Receive and validate" menus The GPU use is located approximately at 90% according to the dashed line shown in the photo and not steep spikes were presented, only small spikes next to each other in the middle of the running

This view presented 163 threads in total.

#### Performance running bars before optimization:

<img src="https://github.com/user-attachments/assets/25e09a4b-c973-4749-ab30-5a03ae467e85" width="500"/>

When the is rendering view is activated in this view, some bars are shown with very high spikes in some moments, the red areas in the bars which indicate overload remain constant during the entry of this view as shown in the photo.


#### Memory Use before optimization:

<img src="https://github.com/user-attachments/assets/9f3e6c7d-4096-4dd1-bea1-c326269e7a0c" width="1500"/>

The total use of memory remains stable with an approximate of 259,3 MB, as shown in thegraph of four colors.

The graph is almost flat at the end without steep spikes with drops or lifts with only small spikes and then the running is flat, indicating an efficient and stable memory use during this specific screen, the use of memory in general is:

- Others: 40,3 MB
- Code: 117,1 MB
- Stack: 4,6 MB
- Graphics: 64,1 MB
- Native: 25,4 MB
- Java: 21,7 MB
- Total: 259,3 MB

Meanwhile, the moment with most memory use presented this memory use:

- Others: 40,1 MB
- Code: 117,6 MB
- Stack: 4,7 MB
- Graphics: 64,1 MB
- Native: 38,3 MB
- Java: 23,2 MB
- Total: 276,5 MB

#### Overdrawing before optimization:

<img src="https://github.com/user-attachments/assets/f117b6ae-4a69-4f5a-bde2-414b70985ffa" width="500"/>

This screen presents alarming levels of overdrawing before the optimization, showing red areas everywhere from the profile picture of the user, all the explore menu and the bottom navigation bar.

---

## 3.2: Detailed profiler, memory and overdrawing information of the screens after micro-optimizations

Here, we will show the four main screens of Kotlin app and its performance

---

### Orders Screen

#### Performance after optimization:

<img src="https://github.com/user-attachments/assets/f84470c0-23ea-41cf-84a9-9f549eca676c" width="1500"/>

Here is the result of the performance of Orders Screen with some interactions like refreshing the view, entering into OrderDetail en exploring the sections between "History", "Buying" and "Selling". The GPU use is located approximately at 75% according to the dashed line shown in the photo, many small spikes appeared in some sections, with less spike height than before the optimization.

This view presented 120 threads in total after the micro-optimization 21 less threads.

#### Performance running bars before optimization:

<img src="https://github.com/user-attachments/assets/6cc10987-580e-4455-ade2-1ec5a6fda8e5" width="500"/>

When the is rendering view is activated in this view, there are not high bars like before the micro-optimization, the red areas in the bars which indicate overload remain constant during the entry of this view.


#### Memory Use after optimization:

<img src="https://github.com/user-attachments/assets/0ff827f6-042f-4331-8519-bde3af659573" width="1500"/>

The total use of memory remains stable with an approximate of 250,8 MB, as shown in thegraph of four colors.

The graph is generally flat without steep spikes with drops or lifts, indicating an efficient and stable memory use during this specific screen and small improvements in memore than before, the use of memory in general is:

- Others: 50,5 MB
- Code: 93,5 MB
- Stack: 4,9 MB
- Graphics: 54,6 MB
- Native: 25,2 MB
- Java: 22,1 MB
- Total: 250,8 MB

Meanwhile, the moment with most memory use presented this memory use:

- Others: 50,3 MB
- Code: 93,5 MB
- Stack: 4,9 MB
- Graphics: 55,2 MB
- Native: 25,5 MB
- Java: 28,5 MB
- Total: 260,3 MB

#### Overdrawing after optimization:

<img src="https://github.com/user-attachments/assets/1b9c1c94-11f8-49cc-81ff-259e0ac9f0c1" width="500"/>

This screen presents significant improvements overdrawing after the micro-optimization, the navigation bar has much less overdrawing and the background could decrease in that, only the refresh button and the orders cards present a red overdrawing.

---

### Find And Offer Screen

#### Performance after optimization:

<img src="https://github.com/user-attachments/assets/fcd4b986-f424-43a8-a42c-5c6c02f90a9a" width="1500"/>

Here is the result of the performance of Find And Offer Screen with some interactions like refreshing the view, entering into sections like "Find detail", the "Offer detail" and entering to "New find" located at the top of the screen. The GPU use is located approximately at 50% according to the dashed line shown in the photo showint much less GPu USE than before.

This view presented 127 threads in total after the micro-optimization - 29 less than before

#### Performance running bars after optimization:

<img src="https://github.com/user-attachments/assets/ab02b4a4-80be-4c25-80ef-183d541d64a1" width="500"/>

When the is rendering view is activated in this view and there are no high bars after the micro-optimication the red areas in the bars which indicate overload remain constant during as shown in the photo.


#### Memory Use after optimization:

<img src="https://github.com/user-attachments/assets/4696ac71-7997-40d6-8526-bf41c3581e66" width="1500"/>

The total use of memory remains stable with an approximate of 203,8 MB, as shown in thegraph of four colors.

The graph is generally flat without steep spikes with drops or lifts with only small spikes at some points, indicating an efficient and stable memory use during this specific screen and small improvements in comparison than before, the use of memory in general is:

- Others: 28,5 MB
- Code: 35,4 MB
- Stack: 4,7 MB
- Graphics: 74,8 MB
- Native: 36,6 MB
- Java: 23,7 MB
- Total: 203,8 MB

Meanwhile, the moment with most memory use presented this memory use:

- Others: 28,7 MB
- Code: 35,3 MB
- Stack: 4,7 MB
- Graphics: 73,6 MB
- Native: 61,3 MB
- Java: 28,5 MB
- Total: 269,8 MB

#### Overdrawing after optimization:

<img src="https://github.com/user-attachments/assets/292d3d8e-53e7-4aa1-bbae-e11207ade4a4" width="500"/>

This screen presents improvements in terms of overdrawing after the micro-optimization, showing the only red areas the cards of the "finds" and the search and refresh buttons, the background had a decline in overdrawing and the bottom navigation bar had a steep decline in overdrawing

---

### Explore Screen

#### Performance after optimization:

<img src="https://github.com/user-attachments/assets/c95ee49b-c5b8-4e86-9563-41c72f4f0451" width="1500"/>

Here is the result of the performance of Explore Screen with some interactions like entering into the en exploring sections like scrolling and entering into "Product detail" and entering to "Publish new products" located at the bottom right of the screen. The GPU use is located approximately at 80% according to the dashed line shown in the photo and not steep spikes were presented, no steep spikes were shown.

This view presented 125 threads in total, 10 less than before the micro-optimization

#### Performance running bars after optimization:

<img src="https://github.com/user-attachments/assets/9518c6b8-4985-46e0-b395-23d0aa01579d" width="500"/>

When the is rendering view is activated in this view, all bars are in a low level, the red areas in the bars which indicate overload remain constant during the entry of this view, showing an improvement in comparison than before the micro-optimization.


#### Memory Use after optimization:

<img src="https://github.com/user-attachments/assets/efe59d90-976a-40eb-83c6-4786f855359b" width="1500"/>

The total use of memory remains stable with an approximate of 214,3 MB, as shown in thegraph of four colors.

The graph is generally flat at the end without steep spikes with drops or lifts with only small spikes at some points and at the beginning, indicating an efficient and stable memory use during this specific screen and small improvements in memory use tan before, the use of memory in general is:

- Others: 26,6 MB
- Code: 41,9 MB
- Stack: 5,1 MB
- Graphics: 74,5 MB
- Native: 36,6 MB
- Java: 23,7 MB
- Total: 214,3 MB

Meanwhile, the moment with most memory use presented this memory use:

- Others: 29,6 MB
- Code: 41,6 MB
- Stack: 5,1 MB
- Graphics: 74,6 MB
- Native: 38,3 MB
- Java: 31,7 MB
- Total: 221,1 MB

#### Overdrawing before optimization:

<img src="https://github.com/user-attachments/assets/807b2e6f-1eeb-4b3e-abe7-e490dcd7e45f" width="500"/>

This screen presents huge levels of improvments in terms in overdrawing after the optimization, showing a steep decline in overdrawing in the background and the bottom navigation bar in color blue, the cards also had a decline in green, the only red areas the hearts located in the top right area of each product card and the button of publish product and sorroundings.

---

### Profile Screen

#### Performance after optimization:

<img src="https://github.com/user-attachments/assets/360346fa-66ca-4c25-b93b-c53426828254" width="1500"/>

Here is the result of the performance of Profile Screen with some interactions like entering into the en exploring sections like entering into the "Wishlist", "Edit Profile", "Validate delivery" and "Receive and validate" menus The GPU use is located approximately at 50% according to the dashed line shown in the photo and not steep spikes were presented, only small spikes in some areas.

This view presented 153 threads in total, 10 less than before

#### Performance running bars after optimization:

<img src="https://github.com/user-attachments/assets/6444ba3a-81ea-49b6-98ad-8432e649cb61" width="500"/>

When the is rendering view is activated in this view, all the bars are in a low level, the red areas in the bars which indicate overload remain constant during the entry of this view as shown in the photo, showing an improvement in comparison than before the micro-optimization.


#### Memory Use after optimization:

<img src="https://github.com/user-attachments/assets/b33a2fe9-c494-4d1f-bda9-4ef199e13aa4" width="1500"/>

The total use of memory remains stable with an approximate of 249,3 MB, as shown in thegraph of four colors.

The graph is almost flat at the end without steep spikes with drops or lifts with only small spikes and then the running is flat, indicating an efficient and stable memory use during this specific screen and a tiny decline in memory use, the use of memory in general is:

- Others: 33 MB
- Code: 100,1 MB
- Stack: 4,5 MB
- Graphics: 50,1 MB
- Native: 32,3 MB
- Java: 29,4 MB
- Total: 249,3 MB

Meanwhile, the moment with most memory use presented this memory use:

- Others: 34,3 MB
- Code: 101,6 MB
- Stack: 4,4 MB
- Graphics: 59,9 MB
- Native: 31 MB
- Java: 33 MB
- Total: 264,2 MB

#### Overdrawing after optimization:

<img src="https://github.com/user-attachments/assets/315264b0-08be-4529-9455-cf1821cd1b6b" width="500"/>

This screen presents massive improvements in levels of overdrawing before the optimization, the background and bottom navigation bar had a steep decline being shown in blue, all the profile options are in green, the buttons of the bottom bar and the only red areas are some arrows located in each options button and the profile button selected.

---


# 4. Implemented BQs

## Sprint 2

### Flutter

### **BQ1: What is the average response time for login and how does it fluctuate during peak hours?**  

#### **Type:** 1
#### **Tool:** Firebase Performance  

#### **Rationale:**  
To ensure a **smooth and efficient search experience**, we will track the **average login time** of users across all sessions. By **monitoring fluctuations during peak hours**, we can identify **bottlenecks** that could degrade the user experience and take informed decisions to make our service better.  

**Implementation:**  
- We integrated **Firebase Performance Monitoring** to **track response times** for user login times.  
- Performance data will be segmented by **time of day** to analyze trends during high-traffic periods.  
- If significant slowdowns are detected, optimizations such as **caching, indexing, or backend scaling** will be prioritized.  

---

### **BQ2: What is the average crash rate per 100 sessions, and does it vary by OS version?**  

#### **Type:** 1
#### **Tool:** Firebase Crashlytics  

#### **Rationale:**  
Ensuring app stability across different devices and OS versions is critical for **user retention**. By analyzing **crash rates per 1,000 sessions**, we can identify device- or OS-specific patterns and prioritize **bug fixes** where they matter most.  

**Implementation:**  
- **Firebase Crashlytics** will track crash occurrences and segment them by **device type** and **OS version**.  
- We will investigate high-crash areas and **fix bugs** that disproportionately affect certain user groups.  
- The goal is to reduce the crash rate and improve the app’s overall **stability and reliability**.  

---

### **BQ3: When do users browse or purchase products most frequently?**  

#### **Type:** 2
#### **Tool:** Firebase In-App Messaging  

#### **Rationale:**  
Understanding peak **browsing and purchasing hours** allows UniMarket to optimize **notifications, promotions, and engagement strategies**. If users are most active during specific time windows, we can **adjust marketing efforts** to **increase conversions** and **boost engagement**.  

**Implementation:**  
- **Firebase Analytics** will log user activity related to **product views and purchases**.  
- **Firebase In-App Messaging** will be used to send notifications or promotions **during peak hours** to increase engagement.  
- If trends indicate **higher evening activity**, we may schedule promotions accordingly to **maximize impact**.  

---

### **BQ4: Which product categories have fewer active listings, sales and search filter usage?**

#### **Type:** 3
#### **Tool:** Firestore Database

#### **Rationale:**  
This question helps us as developers find effectvely which niches are created from our userbase, as the amount of products created, purchased or searched gives us an indication on which labels are the least used, and could be reconsidered to be changed to labels that work alongside what the users want.
  

**Implementation:**  
- **Firestore Database** will update the specific documents that store the amount of times any user has uploaded a product with a specific label, any time a user has purchased a product with a specific label, or used the filters to search by label.
- **The data will be segmented** by user actions, being product creation, purchasing or search
- The analysis will be used by the developers to check which labels have the most usage and which ones the least, and this information will be useful to make the decisions regarding which labels are worth leaving and which ones are not used by the current userbase.

### Kotlin

### **BQ1: What is the impact of our time-based re-engagement notifications on user retention?**

#### **Type:** 4  
#### **Tool:** Firebase Analytics  

#### **Rationale:**  
This question evaluates the effectiveness of our re-engagement notifications on a message displayed at specific intervals of time which reminds users to check the app the following day. By tracking how many users view and interact with this notification, we can assess whether it successfully drives its purpose and increases overall retention, without being intrusive with their privacy. The insights gained will help refine the notification timing and content to ensure optimal impact on user engagement.

**Implementation:**  
- **Firebase Analytics** will track events related to the display and interaction with the re-engagement notification.  
- **Data will be segmented** by user demographics, device type and the time of interaction to reveal trends in re-engagement.  
- The analysis will guide adjustments to our notification strategy and ensuring that timely reminders effectively boost user retention and overall app usage.

---

### **BQ2: Which majors generate the most sales revenue and orders in UniMarket?**

#### **Type:** 3  
#### **Tool:** BigQuery, Looker Studio 

#### **Rationale:**  
To continuously optimize user experience and feature prioritization, we need to clearly identify which majors offer the products that generate the highest sales. Understanding these insights allows us to better target promotional efforts, streamline product categorization, and enhance features or content that resonate most with user preferences.

**Implementation:**  
- Created a scheduled query in BigQuery that runs daily to calculate and store total sales revenue and number of orders segmented by major.
- Exported Firestore collections (orders, Product, and majors) to BigQuery to facilitate relational querying.
- Automated daily execution of the query, inserting results into the sales_by_major table.
- Integrated this table with Looker Studio to provide interactive visualizations, facilitating easy tracking and analysis of product popularity across majors.


## Sprint 3


### Flutter
---

**Type 2 BQ: How can we help sellers avoid losing potential buyers due to unanswered messages?**

When sellers don’t respond to buyer messages promptly, it can lead to missed opportunities and abandoned transactions. Especially in a marketplace where responsiveness can directly impact sales, it’s essential to support sellers in maintaining timely communication.

---

<img src="https://github.com/user-attachments/assets/b38ba862-da99-4f8c-a747-ed1af27a7fe1" alt="Simulator Screenshot" width="300"/>

- **What it does:**  
  This feature visually highlights messages that have gone unanswered for more than a specific time threshold (depending on how long ago it shows a different color). If a buyer message is pending beyond that period, a red warning appears saying:  
  > “Waiting for 13 days – This message requires your urgent attention.”

- **User benefit:**  
  It prompts sellers to act quickly and re-engage with interested buyers, increasing the chances of closing a sale and improving platform responsiveness.

- **Why it matters:**  
  Sellers are often busy or overlook older messages. This subtle but powerful nudge helps prioritize leads that may still be hot and prevents users from missing key opportunities.

- **Flow:**  
  - Triggered automatically when a buyer's message is unanswered past the set limit.  
  - Displays on the message preview in the chat inbox.  
  - Tapping on it takes the seller directly to the conversation for quick follow-up.

- **Impact:**  
  Increases seller responsiveness, builds buyer trust, and directly supports more successful transactions.

--- 

**Type 3 BQ – Reviewing the wishlist feature's relevance:**
> What percentage of products that were liked/wishlisted were actually purchased by the same customer?

**Implementation Approach:**
- Whenever a user completes a purchase, the device uses an isolated process to run a query on the database to check if the purchased product had been wishlisted by the purchasing user before the purchase. If it was, it adds 1 to a counter called `purchase_wishlist` on the remote database. If it had not been wishlisted before, it adds 1 to the counter `purchased_unwwishlisted`.
- Exported to BigQuery for pattern analysis.
- On the analytics dashboard a comparison (Pie chart) can be used to compare how many users have benefitted from the wishlist feature.
![image](https://github.com/user-attachments/assets/1d877ea9-b60b-4a9d-af43-0d3e7687c793)

**Difference from Sprint 2 BQs:**
- Sprint 2's type 3 business questions did not use the analytics pipeline.
- Sprint 3's business question uses the analytics pipeline to its fullest to be able to show graphs on the analytics dashboard, which allow the app's data analysts to check the feature's relevance.

---

**Type 2 BQ – Identifying peak hours for user activity:**

> Which are the times when users purchase orders with the most frequency?

**Implementation Approach:**

- Data was gathered from the `orders` collection in the database, where each document contains timestamps of order purchasing.
- These records represent orders placed by all users. A calculation was performed to identify the hour with the highest number of orders by counting orders for each hour of the day and then selecting the maximum.
- During these peak hours, a pop-up is shown to active users, encouraging them to complete orders before stock runs out due to high traffic. 

This approach identifies the peak times directly by determining the hour with the most orders, improving the chances of engaging users at the right moment.

<img src="https://github.com/user-attachments/assets/0c1a6c24-5559-411e-8294-fde98f304290" width="270"/>

Specifically, to enhance the user experience, a reminder pop-up is displayed during the estimated peak hour to encourage users to finalize their orders before products sell out. To analyze the peak hours more concretely, order data is exported to BigQuery. In BigQuery, the timestamp is processed to separate the hour from the date. Then, the system counts how many orders are completed for each hour of the day. By analyzing this distribution, the hours with the highest number of completed orders are identified. 

On the analytics dashboard, a time series chart is used to visualize the number of completed orders per hour, helping identify peak activity periods throughout the day:

<img width="645" alt="Captura de pantalla 2025-04-26 a la(s) 2 55 05 a  m" src="https://github.com/user-attachments/assets/0ff3621e-3903-4050-a85e-2e62b97dd2b1" />
/>


**Context:**
- This is a Type 2 business question because identifying peak user activity times (in this case peak times related to complete orders) helps the platform optimize the user experience.
- For example, if most users are active in the evening completing orders , sending reminders at that time can increase engagement and conversions.

**Difference from Sprint 2 BQs:**

- In Sprint 2, Type 2 business questions did not involve any process to extract and observe specific insights like the hour from the order timestamps.

- For this question, however, a process was applied to extract the hour from each order's timestamp and count how many orders were created at each hour. This data-driven approach was crucial for identifying peak hours and is used to optimize user engagement by targeting reminders during those peak times.

---

**Type 1 BQ – Measuring search performance:**

> **What is the response time for search queries and how can we ensure consistent performance during peak usage?**


**Implementation Approach:**

- The AI-powered product search was implemented using **Algolia’s Search API**, which indexes all products in real-time.
- To monitor its performance, we accessed Algolia’s analytics dashboard and collected data on **search response times** from **March 26th to April 25th, 2025**.
- The metrics tracked include:
  - **Average response time** across all queries
  - **90th percentile**, showing the time below which 90% of responses fall
  - **99th percentile**, indicating the worst-case performance for nearly all users
- This allowed us to detect if performance degraded during high traffic.

<img width="1033" alt="Captura de pantalla 2025-04-25 a la(s) 9 00 59 p m" src="https://github.com/user-attachments/assets/c82bac80-f1f4-4606-a4ed-df638a458bd9" />


---

**Context:**

- This is a **Type 1 Business Question** because it helps evaluate the **system performance** of a critical functionality: the search engine.
- By answering this, we ensure that **technical performance meets user expectations**, especially during times of high activity, like before class deadlines or student exam periods.
- In the image below, the system demonstrates excellent response times:
  - **1ms average** and **max of 2ms** even during peak days like **April 4–5**.
  - This confirms that the AI search remains stable under load, ensuring uninterrupted discovery for users seeking academic or creative products.

**Difference from Type 2 Business Questions in Sprint 2:**

- During Sprint 2, **search functionality was not implemented**, so no performance analysis was possible.



### Kotlin

---

**Type 2 BQ – Improving User Experience:**
> What products should be recommended to users based on their wishlist and detail view interactions?

**Implementation Approach:**
- Firebase Analytics custom events:
  - `add_to_wishlist`
  - `view_product_detail`
- Exported to BigQuery for pattern analysis.
- SQL query to identify user interest by frequency and tags/majors.
- Recommendations shown in “Explore → Recommended for you”
- New: Push notification sent when a matching product is published.

**Difference from Sprint 2 BQs:**
- Sprint 2 focused on performance and login success (Type 1).
- Sprint 3 BQ focuses on improving engagement based on user behavior.



**Type 2 BQ – Improving User Experience:**
> Which are the reasons why a product listed on Find by one user might increase the chances of another user offering it?

**Implementation Approach:**
- Firebase Analytics custom events:
  - `new_find`
  - `labels`
  - `majors`
- Exported to BigQuery for pattern analysis.
- SQL query to identify which attributes influx on increase the probabilies of a find being offered by someone else.
- Filters shown in “FindAndOffer → From your mayor” to focus on each student's career and improve the search experience
- New: Push notification sent when a matching product is published.

**Difference from Sprint 2 BQs:**
- Sprint 2 Find and Offer didn't had labels to identify filters
- Sprint 3 BQ focuses on identifying product characteristics like the labels and majors that improve engagement between users.

---

## Sprint 4

### **BQ Type 3: Which app screens generate the highest user engagement, and how does interaction frequency correlate with session duration?**

<img width="1154" alt="Screenshot 2025-05-23 at 3 38 28 PM" src="https://github.com/user-attachments/assets/bc5bb73f-1a07-468b-9aa6-db639d0c493e" />

Context:
This is a Type 3 question because it provides strategic insights into user behavior patterns across different app features. By analyzing the relationship between screen interactions and time spent, the product team can identify which features are most valuable to users and which might need optimization. The data reveals that `explore_metrics` dominates both interaction count (1K) and session duration (~1000 minutes), while `chat_metrics` and `find_metrics` show similar interaction patterns but different engagement depths. This analysis guides critical product decisions such as:

- **Feature Prioritization**: Should development resources focus on enhancing the high-performing explore feature or improving the underperforming chat/find features?
- **User Experience Optimization**: Why do users spend significantly more time in explore compared to other screens with similar interaction counts?
- **Product Strategy**: Is the current feature balance meeting user needs, or should the platform restructure navigation to drive more engagement across all features?
- **Performance Benchmarking**: Which engagement metrics indicate feature success, and how can underperforming screens be improved?

Understanding these engagement dynamics helps optimize the user journey, improve feature adoption rates, and ultimately drive better user retention and satisfaction across the mobile platform.

### BQ Type 3: Which "Finds" have the most offers, and how does this impact their visibility?

Context:

This is a Type 3 question because it provides valuable insights into the relationship between the number of offers associated with a "Find" and its visibility. By identifying which "Finds" have the most offers and which have very few, the platform can assess whether additional offers improve engagement and sales. This analysis can guide strategic decisions, such as promoting "Finds" with fewer offers to increase their visibility or adjusting the platform's algorithm to prioritize underperforming "Finds." Understanding this dynamic can help optimize the marketplace and improve overall user satisfaction.

### BQ Type 3: What is the peak hour of realization of offers?

Context:

This is a Type 3 question because it focuses on analyzing user behavior to identify patterns that can inform the introduction of new features or updates to existing ones. Specifically, this question helps uncover when users are most active in offering products, which can guide strategic decisions to optimize the platform's functionality and engagement during those peak hours.

<img width="734" alt="Captura de pantalla 2025-05-23 a la(s) 6 21 10 p  m" src="https://github.com/user-attachments/assets/e18c26fc-b020-4d9d-8ab9-fa4fe5faf398" />

**Kotlin**
### **BQ Type 3: Which product detail screens drive the highest wishlist conversion, and how does view frequency correlate with save rates?**

<img width="734" alt="conversion_pct over time" src="https://github.com/user-attachments/assets/3a4df5d6-3ac0-4dec-ad07-4a287c8a15e0" />

**Context:**  

This is a Type 3 question because it delivers strategic insights into how one key feature—the product detail page—performs in driving user actions. By examining daily conversion rates alongside view counts, the team uncovers which product-detail layouts or content resonate most, and where improvements are needed.

This analysis supports high-level product decisions such as:

- **Feature Prioritization:** Should we invest in redesigning the detail page or enhancing the “add to wishlist” call-to-action to boost saves?  
- **User Experience Optimization:** What elements (images, descriptions, button placement) are causing view spikes with low save rates, and how can we remove friction?  
- **Product Strategy:** Which catalog updates, promotions, or campaigns align with conversion peaks, and how can we replicate those conditions?  
- **Performance Benchmarking:** What is the healthy baseline conversion rate for this feature, and which anomalies (e.g. >100% or 0%) signal tracking issues or unusual user behavior?

By framing the “view → wishlist” flow as a strategic metric, you can pinpoint high-leverage improvements, allocate development resources effectively, and ultimately drive stronger engagement and retention across the app.  


### BQ Type 4: How to determine which orders will have more probabilites to be purchased as soon as possible?

Context:

This is a Type 4 question because it focuses on future behavior specifically which have been registered or pending orders will convert into completed purchases most quickly. By analyzing historical order data and identifying leading indicators and labels depending on the major, the type of each product, the price and so on. If a products is used in more than one mayor the probability of an order being purchased as soon as possible increas. Understanding the characteristics of each product can significantly improve the probabilities of being purchased and optimize the marketing between the buyers and sellers.



# 5. EC Strategies

**Flutter**

1. The eventual connectivity strategy leverages a ConnectivityService to monitor the device's internet connection in real-time. This service emits updates through a Stream whenever the connectivity status changes. The _setupConnectivityListener method listens to this stream and updates the _isConnected and _isCheckingConnectivity variables accordingly. When the device goes offline, the app displays a yellow banner at the top of the screen, informing the user that some features may not work. When the device reconnects to the internet, the banner disappears, and the app resumes normal functionality. This dynamic feedback ensures that users are always aware of their connectivity status. Additionally, the app adapts its behavior based on the connectivity state. If the device is online, the app, for example,  fetches offer details from the server and saves them in SharedPreferences. If the device is offline, the app retrieves the last saved offer details from SharedPreferences. This seamless integration of connectivity monitoring and local storage ensures that users can continue to interact with the app without interruptions, regardless of their network status.

**Kotlin**

- **On-demand sync when opening “My Reviews”**  
  In `MyUserReviewsViewModel.init` we call  
  ```kotlin
  viewModelScope.launch {
    repo.syncRemoteReviewsFor(me)
  }

to fetch all reviews for the current user from Firestore and insert them into Room.

- **Deferred (“offline”) review submission**  
When the user posts a review via
  ```kotlin
  repo.postUserReview(...)

we:

1. Insert a new `UserReviewEntity(status="PENDING")` into Room.

2. Enqueue a `PendingOpEntity` in the local table.

3. A WorkManager job watches network availability, takes `PendingOpEntity` entries and publishes them to Firestore, then updates the corresponding local row to `status="SENT"`.



# 6. Local Storage Strategies

**Flutter**

1. **Shared Preferences**

A local storage strategy uses SharedPreferences to store and retrieve the details of the last selected offer. When a user selects an offer, its details are serialized into a JSON object using jsonEncode. This JSON object includes all relevant fields of the offer, such as its id, price, description, image, userName, timestamp, status, and userId. The serialized JSON is then saved in SharedPreferences under the key "selected_offer". This ensures that the data persists across app sessions and can be accessed later, even when the device is offline. When the user attempts to view an offer while offline, the app retrieves the JSON string from SharedPreferences using the same key. The JSON string is deserialized using jsonDecode to reconstruct the offer details into an OfferModel object. If no data is available in SharedPreferences, the app gracefully handles the situation by displaying an error message to the user, indicating that the details cannot be loaded offline. This strategy ensures minimal storage overhead by only saving the most recently selected offer, while also providing offline access to critical data.

---

**Kotlin**

- **Room as source of truth**  
* Entity:
 ```kotlin
  @Entity(tableName="user_reviews")
  data class UserReviewEntity(
    @PrimaryKey(autoGenerate=true) val localId: Long = 0,
    val orderId: String,
    val targetUserId: String,
    val reviewerUserId: String,
    val rating: Int,
    val comment: String,
    val createdAt: Long,
    val status: String // "PENDING" or "SENT"
  )
```

* DAO methods:

```kotlin
fun observeForUser(uid: String): Flow<List<UserReviewEntity>>
fun observeLatestReviewsFor(uid: String, limit: Int = 10): Flow<List<UserReviewEntity>>
fun averageRatingFor(uid: String): Flow<Double?>
fun countReviewsFor(uid: String): Flow<Int>
suspend fun clearSentReviewsFor(uid: String)
suspend fun insertAll(reviews: List<UserReviewEntity>)
```

* Maintenance of local table

Before inserting fetched reviews we call

```kotlin
userReviewDao.clearSentReviewsFor(userId)
userReviewDao.insertAll(fetchedEntities)
```

to avoid duplicates and keep only the latest.

---

# 7. Multi-Threading Strategies

**Flutter**

- Multithreading Strategy Used: Isolates with compute()

The compute function is used as the multithreading strategy in this code to offload the parsing of university building data to a separate isolate. This ensures that the app remains responsive while handling potentially expensive computations. By leveraging isolates, the app can efficiently process large datasets without impacting the user experience.

```dart

class UniversityBuildingController {
  final FirebaseDAO _firebaseDAO = FirebaseDAO();

  Future<List<UniversityBuilding>> fetchUniversityBuildings() async {
    try {
      final List<Map<String, dynamic>> buildingMaps = await _firebaseDAO.getUniversityBuildings();

    
      final buildings = await compute(_parseBuildings, buildingMaps);

      print("Fetched ${buildings.length} university buildings.");
      return buildings;
    } catch (e) {
      print("Error in UniversityBuildingController: $e");
      return [];
    }
  }
}

```

---

**Kotlin**

* Kotlin Coroutines + `viewModelScope`

Repository methods use `withContext(ioDispatcher)` for Room/Firestore I/O.

Flows are converted to StateFlow in the ViewModel with:

```kotlin
.stateIn(viewModelScope,
         SharingStarted.WhileSubscribed(5_000),
         emptyList())
```

Rating stats combine two flows and launch in viewModelScope:

```kotlin
repo.observeUserRatingStats(uid)
    .onEach { … }
    .launchIn(viewModelScope)
```

* WorkManager

Handles background retries of pending operations (uploads, review posts) in response to connectivity changes.


---

# 8. Caching Strategies

**Flutter**

- **flutter_cache_manager**

The OrdersScreen implements a caching strategy using the flutter_cache_manager library to efficiently handle image loading and improve performance. This strategy ensures that images are stored locally on the device, reducing the need for repeated network requests and enabling offline access to previously loaded images.

The caching is handled in the _loadCachedImage method, which uses the DefaultCacheManager provided by the flutter_cache_manager library. When an image URL is passed to this method, it first checks if the image is already cached locally. If the image exists in the cache, it is loaded directly from the local storage, avoiding a network request. If the image is not found in the cache, it is downloaded from the provided URL and then stored in the cache for future use. This process ensures that images are efficiently managed, even in scenarios where the user is offline.

```dart

Future<File?> _loadCachedImage(String? imageUrl) async {
  if (imageUrl == null || imageUrl.isEmpty) {
    print("No image URL provided.");
    return null;
  }

  try {
    // Attempt to load the image from the cache
    final file = await DefaultCacheManager().getSingleFile(imageUrl);

    if (file.existsSync()) {
      // If the image exists in the cache, load it
      if (_isConnected) {
        print("Image downloaded and cached successfully: $imageUrl");
      } else {
        print("Offline: Loaded image from cache: $imageUrl");
      }
      return file;
    } else {
      // If the image is not in the cache, download and cache it
      print("Image not found in cache, downloading: $imageUrl");
      final downloadedFile = await DefaultCacheManager().getSingleFile(imageUrl);
      print("Image downloaded and cached: $imageUrl");
      return downloadedFile;
    }
  } catch (e) {
    print("Error loading or caching image: $imageUrl. Error: $e");
    return null;
  }
}

```

This method is used in the _buildProductItem widget to load and display product images. The FutureBuilder widget is utilized to handle the asynchronous nature of the _loadCachedImage method, ensuring that the UI updates dynamically based on the image's loading state. If the image is still loading, a CupertinoActivityIndicator is displayed. If the image fails to load or is unavailable, a placeholder SVG image is shown.

```dart

FutureBuilder<File?>(
  future: _loadCachedImage(product["image"]),
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return const CupertinoActivityIndicator();
    } else if (snapshot.hasError || snapshot.data == null) {
      return SvgPicture.asset(
        "assets/svgs/ImagePlaceHolder.svg",
        width: 100,
        height: 100,
        fit: BoxFit.cover,
      );
    } else {
      return Image.file(
        snapshot.data!,
        width: 100,
        height: 100,
        fit: BoxFit.cover,
      );
    }
  },
)

```

- **network_cache_image**

The FindAndOfferScreen uses the cached_network_image package as a caching strategy to efficiently load and display images for "Finds" and related items. This strategy ensures that images are downloaded and stored locally on the device, reducing repeated network requests and improving performance. Once an image is cached, it can be retrieved and displayed even when the user is offline, enhancing the user experience by providing seamless access to previously viewed content. Additionally, the package handles placeholder and error states, ensuring that the UI remains consistent even if an image fails to load.

A snippet of the implementation can be seen here:

```dart

child: find.image.isNotEmpty
    ? ClipRRect(
        borderRadius: const BorderRadius.vertical(top: Radius.circular(12)),
        child: CachedNetworkImage(
          imageUrl: find.image,
          placeholder: (context, url) => const Center(
            child: CupertinoActivityIndicator(),
          ),
          errorWidget: (context, url, error) => const Icon(
            CupertinoIcons.photo,
            size: 40,
            color: CupertinoColors.systemGrey,
          ),
          fit: BoxFit.cover,
        ),
      )
    : const Icon(
        CupertinoIcons.photo,
        size: 40,
        color: CupertinoColors.systemGrey,
      ),

```

---

**Kotlin**

1. **Room-backed cache of all reviews**

Every review (sent or pending) lives in a local table.

2. **UI only displays a limited subset**
“My Reviews” screen collects from:

```kotlin
repo.observeLatestReviewsFor(me, limit = 10)
```

so the list never grows beyond 10 items in the UI.

3. **Global stats over entire local dataset**

`averageRatingFor()` and `countReviewsFor()` compute over all rows with `status = "SENT"`, regardless of the 10-item limit.

4. **Pending vs Sent separation**

Only rows marked `status = "SENT"` appear in UI lists and feed into caching/stats; `PENDING` rows wait until confirmed.

---

# 9. Sprint 4 Conclusion and Ethics Video

https://www.youtube.com/watch?v=sAgApbTlU2c

## Final Reflections

As we conclude Sprint 4 and with it, our development journey for UniMarket, we look back with pride at what we've accomplished together. This final sprint represented the culmination of our collective vision—a community-driven platform that revolutionizes campus commerce while upholding the highest ethical standards.

## UniMarket's Legacy

What began as an ambitious project has matured into a fully-realized platform that addresses genuine needs within university communities. UniMarket now stands as a testament to what can be achieved when technical excellence is guided by ethical considerations and user-centered design principles.

Our implemented value proposition has been validated through robust testing and analytics, confirming that we've created a platform that is:

- **Inclusive and Accessible**: Working seamlessly for all students regardless of connectivity limitations
- **Secure and Trustworthy**: Protecting sensitive transactions and user data even in challenging environments
- **Efficient and Responsive**: Delivering exceptional performance through careful optimization
- **Community-Focused**: Facilitating meaningful connections through academic commerce

## Looking Forward

While this marks the end of our formal development sprints, we believe that UniMarket has the potential to continue evolving and growing. The foundation we've established—both technically and ethically—provides a solid platform for future enhancements.

We extend our sincere gratitude to everyone who has supported this journey, from our mentors and advisors to the university community members who provided invaluable feedback. Your insights have been instrumental in shaping UniMarket into the exceptional platform it is today.

As we close this chapter, we do so with confidence that UniMarket will make a meaningful difference in campus communities, simplifying academic commerce while fostering connections between students.

*— The UniMarket Development Team*
