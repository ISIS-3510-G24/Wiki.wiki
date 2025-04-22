
# Sprint 3 - App Implementation and Definition

## 1. Sprint 2 Features

- List of all features implemented in Sprint 2
- Updates or improvements made based on oral exam feedback

## 2. Eventual Connectivity Strategy

- Description of eventual connectivity scenarios
- Justification of design choices
- Explanation of app behavior under each scenario
- Implementation details

### Kotlin

---

**Scenarios Covered:**
- **Cold-start offline**  
  First launch (or after kill) with no network.  
- **View/navigation offline**  
  User switches screens when connectivity is lost; no new data.  
- **Action-requires-online**  
  Login, registration, loading products, publishing, profile updates.  
- **Background sync retry**  
  Queued operations (publish, profile saves, auth) resume when network returns.

**Design Justification:**
- **Connectivity checks** via `ConnectivityManager` before each network call prevents silent failures.  
- **Firestore offline persistence** ensures data reads/writes cache locally :contentReference[oaicite:0]{index=0}&#8203;:contentReference[oaicite:1]{index=1}.  
- **Immediate user feedback**: “Offline” banner + Snackbars, per Do’s/Don’ts :contentReference[oaicite:2]{index=2}&#8203;:contentReference[oaicite:3]{index=3}.  
- **WorkManager** for critical write operations ensures automatic retry on reconnect :contentReference[oaicite:4]{index=4}&#8203;:contentReference[oaicite:5]{index=5}.  
- **Consistent UX**: Avoid blank screens or infinite spinners; always inform via messages.

**App Behavior:**
| Scenario                   | User Feedback                   | Behavior                                                                                   |
|----------------------------|---------------------------------|--------------------------------------------------------------------------------------------|
| Cold-start offline         | “You’re offline” banner         | Show cached Explore/Product lists; disable online-only buttons.                            |
| View/navigation offline    | Snackbar “No connection”        | Display last-cached UI immediately; hide loading indicators.                              |
| Login/Register offline     | Dialog “Will complete later”    | Queue auth request via WorkManager; persist form inputs in DataStore.                     |
| Publish while offline      | Snackbar “Queued—will publish”  | Enqueue WorkManager job; show product in “Pending” state in UI.                           |
| Network returns            | Snackbar “Back online—retrying” | WorkManager retries jobs; hide offline banner.                                            |

**Implementation:**
```kotlin
// 1) Check connectivity
fun Context.isOnline(): Boolean {
  val cm = getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
  return cm.activeNetworkInfo?.isConnected == true
}

// 2) Enable Firestore offline persistence
FirebaseFirestore.getInstance().firestoreSettings =
  FirebaseFirestoreSettings.Builder()
    .setPersistenceEnabled(true)
    .build()

// 3) Enqueue publish with WorkManager
fun enqueuePublish(context: Context, productJson: String) {
  val data = workDataOf("product" to productJson)
  val req = OneTimeWorkRequestBuilder<PublishWorker>()
    .setInputData(data)
    .build()
  WorkManager.getInstance(context)
    .enqueueUniqueWork("publish", ExistingWorkPolicy.REPLACE, req)
}
```

---

## 3. Business Questions (BQs)

- List of all BQs implemented for Sprint 3 (one per team member)
- Description of each BQ
- Implementation approach
- How these differ from Sprint 2 BQs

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

---
## 4. Multi-threading/Concurrency Strategy

- Description of implementation
- Justification of approach
- Code examples
- New functionality implemented (if Sprint 2 features didn't require this)

### Kotlin

---

**Implementation:**
- Using **Kotlin Coroutines** with `viewModelScope.launch(Dispatchers.IO)`
- All heavy tasks (Firestore reads/writes, image uploads) handled in background threads.

**Justification:**
- Prevents UI from freezing
- Enables concurrent execution of long-running tasks

**Code Example:**
```kotlin
viewModelScope.launch(Dispatchers.IO) {
    val result = FirebaseFirestore.getInstance()
        .collection("Product")
        .get()
        .await()
    _products.value = result.map { it.toObject(Product::class.java) }
}
```

## 5. Local Storage Strategy

- Description of implementation
- Justification of approach
- Code examples
- New functionality implemented (if Sprint 2 features didn't require this)

### Kotlin

---

**Implementation:**
- **Room** database to persist products, wishlist, and orders.
- **DataStore** for lightweight preferences (onboarding state, filters).

**Justification:**
- Room allows offline access and synchronization logic.
- DataStore is ideal for simple flags or user settings.

**Code Example (Room Entity):**
```kotlin
@Entity
data class WishlistEntity(
    @PrimaryKey val productId: String,
    val userId: String,
    val addedAt: Long,
    val synced: Boolean = false
)
```

## 6. Eventual Connectivity Implementation

- Description of how each functionality handles connectivity issues
- Implementation details
- New functionality implemented (if Sprint 2 features didn't require this)

### Kotlin

---

**Connectivity Handling per Screen:**

| Screen/Feature           | Offline Behavior                    | Reconnection Behavior                    |
|--------------------------|--------------------------------------|------------------------------------------|
| ExploreScreen            | Loads cached products from Room      | Refreshes products from Firestore        |
| ProductDetailScreen      | Displays cached product              | Wishlist updates sync on reconnect       |
| WishlistScreen           | Shows locally stored wishlist items  | Changes are queued and synced later      |
| Profile / EditProfile    | Updates stored locally               | Worker syncs Firestore updates           |
| PublishProductScreen     | Temporarily stores data in Room      | Image and Firestore syncs on reconnect   |
| ValidateDeliveryScreen   | QR generation works offline          | Syncs order/product status on reconnect  |

**Tech Used:**
- Firestore native persistence
- Room + synced flag
- WorkManager for retry jobs
- Network reconnection listener via `ConnectivityManager`

---

## 7. Caching Strategy

- Description of implementation
- Justification of approach
- Code examples
- New functionality implemented (if Sprint 2 features didn't require this)

### Kotlin

---

**Implementation:**
- Data caching:
  - Room DB for structured content (products, wishlist, profile)
  - StateFlow in ViewModels to retain in-memory state
- Image caching:
  - Coil automatically caches downloaded images on disk

**Justification:**
- Reduces unnecessary API calls and enhances perceived speed
- Ensures continuity of experience without network

**Memory Caching Example:**
```kotlin
val _products = MutableStateFlow<List<Product>>(emptyList())
```

**Image Caching Example (Coil):**
```kotlin
Image(
    painter = rememberAsyncImagePainter(product.imageUrls.firstOrNull()),
    contentDescription = "Product image"
)
```