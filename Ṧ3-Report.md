
# Sprint 3 - App Implementation and Definition

## 1. Listing of all Features

## Flutter

## New features for the Viva Voce re-defense

### 1. LiDAR-Based Measurement Mode  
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

## Business Question Type 2 (BQ2)

### How can we help sellers avoid losing potential buyers due to unanswered messages?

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

### Smart feature: AI-Powered Product Search with Algolia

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

### Location based "finds" recommendations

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

### Voice-powered "Finds" creation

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


### Gallery upload for "offer" creation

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


## Old features (The sames that are described in the sprint 2 wiki deliverable)

### **1. Sensor: QR Camera**  
The application integrates a **QR code scanner** using the device's camera. This feature enables quick access to product details, allowing users to scan QR codes instead of manually searching for items. (More on that ahead). 

<img src="https://github.com/user-attachments/assets/eeb63781-6d33-4d65-abf2-40e072e2eca1" alt="QR Camera Scanner Screenshot" width="300" height="auto">

### **2. Type 2 Question related Feature: Product Preferences in Home Screen**  
Users can refine their browsing experience with **custom recommendations** based on their interests. These filters applied automatically to their home screen ensure that products shown are tailored to individual preferences like their major, improving usability and engagement. 

<img src="https://github.com/user-attachments/assets/fa8997c6-3ec5-4666-95a7-17c7ec191ea6" alt="Product Preferences Screenshot" width="300" height="auto">

### **3. Context-Aware Feature: Bluetooth Proximity**  
The app leverages **Bluetooth connectivity** to detect nearby users to securely complete transactions with the QR only if the users are in proximity.

https://github.com/user-attachments/assets/953733e9-074d-4268-a94a-3bc1c9a414a2

### **4. Smart Feature: Wishlist Activity Notifications**  
Users receive **notifications** when items in their wishlist are not available. This helps them stay informed about demand changes, ensuring they don’t miss out on popular products.  

<img src="https://github.com/user-attachments/assets/f1c6731d-179e-4248-aa5d-9e6039b6b870" width="400" height="auto">

### **5. Authentication**  
A secure authentication system is already implemented, allowing users to **sign in, register, and manage their accounts** within the platform.  

<img width="350" alt="Captura de pantalla 2025-03-19 a la(s) 4 23 02 p m" src="https://github.com/user-attachments/assets/dd0bcd23-6311-411c-9058-0be310e3ed66" />


### **6. External Services: In-App Messaging**  
The app integrates **Firebase In-App Messaging**, enabling intelligent communication through campaigns. This answers a Type 2 question about reviews.

<img width="390" alt="Captura de pantalla 2025-03-19 a la(s) 4 20 39 p m" src="https://github.com/user-attachments/assets/8181f0dd-df3b-490f-b203-9178bda79e62" />


### **7. Mini Feature: Fake Payment System**  
A simulated **payment system** allows users to complete transactions within the app **without real monetary transactions**. This is useful for testing, UI demonstration, and non-monetary exchanges.

<img width="496" alt="Captura de pantalla 2025-03-19 a la(s) 4 28 19 p m" src="https://github.com/user-attachments/assets/06c6da6b-68ea-4db4-8637-5810207c5b52" />

### **8. Onboarding Screen**  
The **onboarding screen** introduces new users to the core functionalities of UniMarket. It provides an overview of how to **search, offer, and purchase** items, ensuring a smooth first-time experience.  

https://github.com/user-attachments/assets/88b81ab8-88db-4c82-991a-abc78d50208f

## **9. Extra: Splash Screen**  
A **splash screen** enhances the app’s branding while **loading essential resources** before the main interface appears. It ensures a polished and professional user experience.  

https://github.com/user-attachments/assets/7f9e316f-bb1a-4e2f-932a-52370724fe78

## **10. Find and Offer Screen**  
This screen allows users to either **search for products** (Find) or **list items for sale or exchange** (Offer). It serves as the core interface for browsing and offering items within UniMarket.  

<img width="375" alt="Image" src="https://github.com/user-attachments/assets/fb2e8176-4d06-4785-afc8-a9e2679dd9cd" />

**For submitting a "find":**

<img width="394" alt="Image" src="https://github.com/user-attachments/assets/ba614951-5b2c-408f-80b5-a3090cc1808a" />

**For submitting an "offer":**

<img width="393" alt="Image" src="https://github.com/user-attachments/assets/25a2bc19-9faa-40fc-8e2f-14d2f0c100a5" />

**For reviewing the offers of a "find":**

<img width="398" alt="Image" src="https://github.com/user-attachments/assets/18d82562-e276-4ed8-8884-0e152978b40d" />

## **11. Order Tracking Screen**  
Users can **track the status of their orders** in real-time, ensuring they stay informed about purchases and deliveries.  

**For the buyer:**

<img width="348" alt="Image" src="https://github.com/user-attachments/assets/a1f0977c-abd7-4167-83b1-5932d243d520" />

<img width="370" alt="Image" src="https://github.com/user-attachments/assets/8d09af6f-05cc-470d-ae42-fdd0c8be1aac" />

**For the seller:**

<img width="359" alt="Image" src="https://github.com/user-attachments/assets/c64bd1a7-1290-4e8f-838b-b5fde28b2855" />

## **12. Upload Product**
Users can upload a product with smart fetching of the majors and classes.

https://github.com/user-attachments/assets/d8136678-d43c-4ea1-8d0b-00a0a7965712

## **13. Edit user profile** 
Users can edit their profile
![Simulator Screenshot - iPhone 16 Pro - 2025-03-19 at 16 34 47](https://github.com/user-attachments/assets/78f56961-e224-4b99-b93b-50294f847faf)

## **DEMO**

https://github.com/user-attachments/assets/f01b4dbe-edd2-4e64-a52a-50951fb533d2


## Kotlin

---

## New features for the Viva Voce re-defense

### 1. Publish New Find 
Allows users to publish a new request about finding something a student needs

https://github.com/user-attachments/assets/5341b2dd-878b-45e2-afe9-25f1fd8c50d3

### **2. Publish new product Feature:** 

This feature allows to each user to publish a product to the app

https://github.com/user-attachments/assets/9707e68c-0daa-4c15-b38e-a28fedba8666

### **3. Verify Delivery:** 

This feature allows the user to confirm if the transaction is succesful after buying a product

### **4. List Products:** 

This feature organizes the products based on the interests of each user apliccating criteria like de major or labels

### **5. List Finds and Offers**

This feature filters the finds depending on the major of each student


Old features done/improved during Sprint 2

### **1. Sensor Feature:** 

Users can refresh products with the tip which is about shaking their devices and the refresh feature completes.

https://github.com/user-attachments/assets/d3de6123-f192-401b-8ac5-f0f657484920

- Updates or improvements: This feature did not had improvements, it was correctly implemented

### **2. Type 2 Related Feature:** 

Users can importe their exploring experiences with recommendations where the app makes filters to each user's interests like their major and ensure all the products are shown according to that criteria, improving general user experience even in the main menu.

<img src="https://github.com/user-attachments/assets/b2d2984e-99f5-404f-a713-d8e82a38ac3d" width="400" height="auto">

- Updates or improvements: Implementing the filters based on the major of each student on the Explore Screen

### **3. Context-Aware Feature:** 

The app provides the possibility of a seller using a QR code and the buyer can scan that of a specific product and it will scan it

#### Validate delivery (Seller)

https://github.com/user-attachments/assets/544bcac8-2d3f-43b6-8caf-7f7403d73636

#### Receive & Validate (Buyer)

https://github.com/user-attachments/assets/3967cde5-5887-4c08-8835-c20ec0feb08c

- Updates or improvements: Implementing an actual context-aware feature which focuses on the state of the context of the orders

### **4. Smart Feature:** 

When the user enters a screen, they will see an important announcement regarding what has happened to their desired products. For example, this will notify the user that one of the items on their wish list is not available anymore

https://github.com/user-attachments/assets/7b305e89-771c-4726-8cb0-3e71460a5989

<img src="https://github.com/user-attachments/assets/0ad40c9c-6512-4f05-ae6b-dd9c567e1bb3" width="400" height="auto">

- Updates or improvements: Implementing an actual smart feature which notifies an user when a product is not available anymore based on the status of each product in firebase

### **5. Authentication Feature:** 

This feature gives the option of registration and login into the app

- Updates or improvements: This feature did not had improvements, it was correctly implemented

- Registration Process

https://github.com/user-attachments/assets/d4e60dcd-f000-4300-9e0c-638a02ec78cd

- Updates or improvements: This feature did not had improvements, it was correctly implemented

- Login Process

https://github.com/user-attachments/assets/ecb4aaeb-ebe2-44e2-a566-fe0eda8d3ee4

- Updates or improvements: This feature did not had improvements, it was correctly implemented

### **6. External Services Feature:** 

The app integrates Firebase In-App Messaging, enabling intelligent communication through campaigns. 

This feature has access into other applications like the gallery of the device and when the product is created a banner appears

https://github.com/user-attachments/assets/cff8399f-5793-479f-8d9c-6e816ce79c8a

- Updates or improvements: This feature did not had improvements, it was correctly implemented

### **7. Onboarding Screen:** 

This screen welcomes the users on the App with the possibility of skipping or not the intro

https://github.com/user-attachments/assets/e1a4e1a4-a204-48cd-b86c-d25cc78a8aef

- Updates or improvements: This feature did not had improvements, it was correctly implemented

### **8. Find And Offer Screen:** 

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
- **Firestore offline persistence** ensures data reads/writes cache locally.  
- **Immediate user feedback**: “Offline” banner + Snackbars, per Do’s/Don’ts.  
- **WorkManager** for critical write operations ensures automatic retry on reconnect.  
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

// 2) Enqueue publish with WorkManager
fun enqueuePublish(context: Context, productJson: String) {
  val data = workDataOf("product" to productJson)
  val req = OneTimeWorkRequestBuilder<PublishWorker>()
    .setInputData(data)
    .build()
  WorkManager.getInstance(context)
    .enqueueUniqueWork("publish", ExistingWorkPolicy.REPLACE, req)
}
```
App Behavior:

https://github.com/user-attachments/assets/68bab7ba-b746-437c-a4da-ae9711ab3581

<img src="https://github.com/user-attachments/assets/70485ce4-867f-48a8-bf4c-67931df9a204" width="400" height="auto">

---
### Flutter

#### Eventual connectivity scenario 1
<table style="border-collapse: collapse; width: 100%; border: 1px solid #ccc;">
  <tr>
    <td bgcolor="#4a86e8" style="color: white; padding: 10px; border: 1px solid #ccc;"><b>Id connectivity scenario</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">1</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>Event description</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">A client has recently purchased a product and is currently on their way to meet the seller to receive the purchased product. The seller is trying to create the QR code for the delivery validation, but they did not pay for their monthly data plan, and their phone has no connectivity.</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>System response</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">If the seller has previously checked the “Validate a product delivery (Seller)” menu, the data needed to generate a QR code is saved locally on the device’s cache, so that it can generate the validation QR without connection to the remote database. It stores everything needed for the “GENERATE QR CODE” screen to work as normally.</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Possible Antipatterns</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">2, 3, 7</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Caching + Retrieving strategy</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">4. Cached on network response</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Storage Type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;"> 3.b - Flutter Cache Manager</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Stored data type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">JSON file managed by the package flutter_cache_manager, which includes the information needed to load the HashMap containing the information regarding the products that can be delivered.  </td>
  </tr>
</table>

**Design Justification:**

For this specific feature, it is reasonable to have a need for the user to fetch successfully the data regarding the purchased orders they can deliver at least once, and after that, they can access that same list of orders and their respective QR values without internet. 

**Strategy Design:**
![image](https://github.com/user-attachments/assets/06e02c95-46c4-4538-b350-34a50ea143d8)



**Implementation:**

```dart
class _QrGenerateState extends State<QrGenerate> {
  //Cache Manager class to be able to store the data needed to generate the QRs
  final cache = DefaultCacheManager();
 
  Map<String, Map<String, dynamic>>? _productsWithHashes;

  ...
  
  //Method to map in cache the data fetched (it needs to fetch the data at least once)
  Future<void> _storeInCache(String key, Map<String, dynamic> data) async {
    try {
      final jsonString = json.encode(data);
      final bytes = Uint8List.fromList(utf8.encode(jsonString));
      await cache.putFile(key, bytes);
    } catch (e) {
      debugPrint("Error storing in cache: $e");
      throw e; // Re-throw to trigger fallback
    }
  }

  ...

  // Eventual connectivity method to fallback to cache if it isn't able to fetch from firestore
  Future<void> _handleFetchError(String cacheKey) async {
    try {
      debugPrint("Attempting to load from cache...");
      final fileInfo = await cache.getFileFromCache(cacheKey);
      
      if (fileInfo != null ) {
        final jsonStr = await fileInfo.file.readAsString();
        final decoded = json.decode(jsonStr) as Map<String, dynamic>;

        if (mounted) {
          setState(() {
            _productsWithHashes = decoded.cast<String, Map<String, dynamic>>();
            _isLoading = false;
          });
        }
        debugPrint("Loaded products from cache");
        return;
      }
    } catch (cacheError) {
      debugPrint("Cache read error: $cacheError");
    }
}
```

**App Behavior:**


https://github.com/user-attachments/assets/4358ace8-8db5-48de-bf58-7d2d67e13749



#### Eventual connectivity scenario 2
<table style="border-collapse: collapse; width: 100%; border: 1px solid #ccc;">
  <tr>
    <td bgcolor="#4a86e8" style="color: white; padding: 10px; border: 1px solid #ccc;"><b>Id connectivity scenario</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">2</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>Event description</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">A client is currently trying to log into the app’s authentication system, but their device is currently offline.</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>System response</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">If the user has logged in previously, their login credentials are stored securely by the package secure_storage (which uses Keychain for iOS). Because of this, if the device detects that it is not connected to the internet, it will attempt to login using the locally stored credentials, and, if the login is successful, it will warn the user that they can use the app while offline, but some features may be limited.</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Possible Antipatterns</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">3, 7, 8</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Caching + Retrieving strategy</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">3.Network falling back to cache</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Storage Type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;"> 3.c – iOS Keychain</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Stored data type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">Key-value &lt;string, string&gt, which stores the user’s email and password.  </td>
  </tr>
</table>


**Design Justification:**

For this specific authentication feature, it is reasonable to use the tools by the Apple Development Team regarding storing securely credentials and other senses of sensitive data, which is the Keychain tool. With this, the Unimarket development team thinks it is a great idea to develop an EC strategy that allows the app to securely store the sent credentials so that the user can log in again (using either Biometrics or the same credentials as before) without the need of connection to the internet.

**Strategy Design:**

![image](https://github.com/user-attachments/assets/7eded875-df1a-4c0a-9124-9718ea9d20be)



**Implementation:**

```dart

  Future<void> _attemptLogin(String email, String password) async {
  // First validate inputs
  if (email.isEmpty || password.isEmpty) {
    _showLoginError('Please enter both email and password');
    return;
  }

  try {
    // Try online login first with timeout
    final success = await _firebaseDAO.signIn(email, password)
      .timeout(const Duration(seconds: 10));
    
    if (success && mounted) {
      debugPrint('Online login successful');
      await BiometricAuthService.saveCredentials(email, password);
      Navigator.pushReplacementNamed(context, '/home');
      return;
    }
    //if it didn't get a return == true, attempt again using offline functionality
    _checkOfflineCredentials(email, password);
}


```
**App Behavior:**

<img src="https://github.com/user-attachments/assets/f4f24e5d-b1c9-4526-af5f-3cf8fd88e6e6" width=25% height=25%>


#### Eventual connectivity scenario 3
<table style="border-collapse: collapse; width: 100%; border: 1px solid #ccc;">
  <tr>
    <td bgcolor="#4a86e8" style="color: white; padding: 10px; border: 1px solid #ccc;"><b>Id connectivity scenario</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">3</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>Event description</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">A client is currently trying to register a new user, but the device is currently offline.</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>System response</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">When the user taps on the “Create Account” button and the device detects itself being online, it shows the user a pop-up message that asks them to attempt to first reconnect to the internet and then try again. The user’s data on the text fields is not deleted, so when the device is back online, the user has an easy way to register and access the app’s functionalities.</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Possible Antipatterns</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">1,2,3, 7, 8</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Caching + Retrieving strategy</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">6.Generic fallback</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Storage Type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;"> None</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Stored data type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">None  </td>
  </tr>
</table>


**Design Justification:**

For this specific authentication feature, there are not many other alternatives that could have been taken in regards to having a workaround for no internet connection when registering a new user. Since it is most likely a cold start (the device's first time on the app), there is not much that the app could have fetched already in order to have it saved up on local stroage or cache, so it is more reasonable to deny the user registry until the device is back online.

**Strategy Design:**

![image](https://github.com/user-attachments/assets/9a9a7a7e-2c39-4a12-93e8-67340b75f595)


**Implementation:**

```dart

Future<bool> _signUp() async {
  
  ...

  ...
  try {
    // Check internet connection first
    final hasConnection = await _checkInternetConnection();
    //If there is none, show the user a banner that alerts them of the lack of connectivity
    if (!hasConnection) {
      _showNoInternetPopup();
      return false;
    }

    await _firebaseDAO.createUser(
      email, 
      password, 
      bio, 
      displayName, 
      selectedMajor!
    );
    await BiometricAuthService.saveCredentials(email, password);
    return true;
  } on FirebaseAuthException catch (e) {
    _handleFirebaseAuthError(e);
    return false;
  } on SocketException catch (_) {
    _showNoInternetPopup();
    return false;
  } catch (e) {
    debugPrint("Signup error: $e");
    _showErrorAlert('An unexpected error occurred. Please try again.');
    return false;
  }
}


Future<bool> _checkInternetConnection() async {
  try {
    final result = await InternetAddress.lookup('google.com');
    final isConnected = result.isNotEmpty && result[0].rawAddress.isNotEmpty;
    if (mounted) {
      setState(() {
        _isConnected = isConnected;
      });
    }
    return isConnected;
  } on SocketException catch (_) {
    if (mounted) {
      setState(() {
        _isConnected = false;
      });
    }
    return false;
  }
}

```

**App Behavior:**

<img src="https://github.com/user-attachments/assets/e419ca40-da41-4d8d-9117-88c91b1aa5bf" width=25% height=25%>


#### Eventual connectivity scenario 4
<table style="border-collapse: collapse; width: 100%; border: 1px solid #ccc;">
  <tr>
    <td bgcolor="#4a86e8" style="color: white; padding: 10px; border: 1px solid #ccc;"><b>Id connectivity scenario</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">4</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>Event description</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"A product buyer is currently in the process of receiving a product from the seller, and the seller is already on the QR screen. Before the buyer can scan the QR, its device loses connectivity.</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>System response</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">When the device’s camera scans the QR code and detects it is offline, it will queue into Hive’s local storage a request to the database to update the order status to delivered. When the device goes back online, it will attempt to empty the queue by fulfilling all of the locally stored requests.</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Possible Antipatterns</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">2, 8, 9</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Caching + Retrieving strategy</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">5. Cache then network</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Storage Type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;"> 3.c – Hive </td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Stored data type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">Key-value &lt;string, string&gt, which stores the order’s ID and confirmation hash to be able to update the database’s order status once back online</td>
  </tr>
</table>



**Design Justification:**

For this QR scan feature that involves updating an order document on the remote database, it was imperative for the user to be able to complete its purchase order without the need of connectivity. Because of this, it makes sense to load the request information (the order ID) somewhere locally, so it was chosen to pick Hive for this role, as there really is not much data that needs to be saved up to be able to complete the query, so Hive is perfect for this role. It was decided to design this strategy so that as soon as the device notices it is back online, it checks all of the unsent order updates stored on Hive and sends the request for each one of them without the user needing to do anything else.

**Strategy Design:**

![image](https://github.com/user-attachments/assets/2c7b7b8c-0a46-4e86-a3ef-e6be99e66c72)



**Implementation:**

```dart

@override
Widget build(BuildContext context) {
  return CupertinoPageScaffold(
    navigationBar: CupertinoNavigationBar(
      middle: const Text("Scan the QR code on the seller's phone"),
    ),
    child: MobileScanner(
      controller: MobileScannerController(
        detectionSpeed: DetectionSpeed.noDuplicates,
        returnImage: true,
      ),
      onDetect: (capture) async {
        final List<Barcode> barcodes = capture.barcodes;

        for (final barcode in barcodes) {
          final hashConfirm = barcode.rawValue;
          if (hashConfirm != null && _hashAndOrders!.containsKey(hashConfirm)) {
            final orderId = _hashAndOrders![hashConfirm];
            
            if (orderId != null) {
              try {
		//THE RELEVANT PART
                // Try online update first
                await _firebaseDAO.updateOrderStatusDelivered(orderId, hashConfirm);
                _showSuccessDialog();
              } catch (e) {
                // If offline, save to Hive queue
                await OfflineQueueService.addOrderUpdate(
                  orderId: orderId,
                  hashConfirm: hashConfirm,
                );
                _showOfflineSuccessDialog();
              }
            }
          } else {
            _showErrorDialog("The QR code is invalid, try again.");
          }
        }
      },
    ),
  );
}

...
(on the main.dart file)

  // Start listening for connectivity changes to process queue
  connectivityService.onRestoredConnection(() {
    _processPendingUpdates();
  });

  void onRestoredConnection(Function callback) {
    _connectivity.onConnectivityChanged.listen((results) {
      final isConnected = results.any((r) => r != ConnectivityResult.none);
      if (isConnected && !_hasConnection) {
        callback();
      }
      _updateConnectionStatus(results);
    });
  }
//If the connection is back on, the device will reattempt to update all of the orders it previously couldn't
Future<void> _processPendingUpdates() async {
  final updates = await OfflineQueueService.getPendingOrderUpdates();
  final dao = FirebaseDAO();
  
  for (final update in updates) {
    try {
      await dao.updateOrderStatusDelivered(
        update['orderId'] as String,
        update['hashConfirm'] as String,
      );
      print('Processed queued updates successfully');
      await OfflineQueueService.removeOrderUpdate(updates.indexOf(update));
    } catch (e) {
      print('Failed to process queued update: $e');
      break;
    }
  }
}

```

**App Behavior:**

https://github.com/user-attachments/assets/8a826004-373a-4989-b153-62f3ddef7f09




## Eventual Connectivity Scenario 5
<table style="border-collapse: collapse; width: 100%; border: 1px solid #ccc;">
  <tr>
    <td bgcolor="#4a86e8" style="color: white; padding: 10px; border: 1px solid #ccc;"><b>Id connectivity scenario</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">5</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>Event description</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">The user is going to query the same search he has done before</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>System response</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">Since the system has stored the last 5 queries in cache, we don't have to call the cloud function again, just bring the query from the cache and render those products again</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Possible Antipatterns</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">2, 4, 9</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Caching + Retrieving strategy</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">1, 4</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Storage Type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">Local Storage</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Stored data type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">Key-value &lt;string, string&gt;</td>
  </tr>
</table>

**Strategy Design:**  
```mermaid
sequenceDiagram
    participant User as User
    participant App as App (Flutter)
    participant Cache as Local Cache
    participant Algolia as Algolia Service
    
    User->>App: Enter search query
    App->>Cache: Check if query exists in cache
    
    alt Query found in cache
        Cache-->>App: Return cached search results
        App-->>User: Display cached results immediately
        
        Note over App,Algolia: Optional background verification
        App->>Algolia: Check for updated results (optional)
        Algolia-->>App: Return latest results (if different)
        App->>Cache: Update cache if needed
        App-->>User: Update display if necessary
    else Query not in cache
        Cache-->>App: No cached results available
        App->>Algolia: Perform search query
        Algolia-->>App: Return search results
        App->>Cache: Store results in cache
        App-->>User: Display search results
    end
    
    User->>App: Same search query later
    App->>Cache: Find query in cache
    Cache-->>App: Return cached results
    App-->>User: Display results without network request
```

**Design Justification:**  
For this specific feature, it is important to ensure that users experience immediate response times when searching for products they have previously queried. By caching the last 5 searches, we reduce unnecessary network calls, improve performance, and allow users to retrieve relevant results even under poor connectivity conditions.


**Implementation:**  

To avoid repeated calls to Algolia for the same search query, we implement a **simple in-memory cache** using a `Map<String, List<ProductModel>>`.  
This improves performance and reduces unnecessary network traffic when users search for the same terms multiple times in a session.

```dart
// algolia_service.dart

// In-memory search result cache: maps query strings to product lists
final Map<String, List<ProductModel>> _searchCache = {};
```

Before performing a network request, we check if the query already exists in the cache.  
If so, we return the cached results directly without hitting the API.

```dart
Future<List<ProductModel>> searchProducts(String query) async {
  // Return cached results if available
  if (_searchCache.containsKey(query)) {
    print('Using cached results for query: $query');
    return _searchCache[query]!;
  }

  // Otherwise, fetch from Algolia
  ...
```

If the query is not cached, we execute the search using the Algolia SDK,  
parse the result into `ProductModel`s, and store them in the cache for future reuse.

```dart
  try {
    AlgoliaQuery algoliaQuery = _algolia.instance.index('product')
        .query(query)
        .setHitsPerPage(50);

    AlgoliaQuerySnapshot snapshot = await algoliaQuery.getObjects();

    List<ProductModel> products = snapshot.hits.map((hit) {
      return AlgoliaAdapter.convertToProductModel(hit.data);
    }).toList();

    // Store the result in the in-memory cache
    _searchCache[query] = products;

    // Also persist the query to the search history
    await _addToSearchHistory(query);

    return products;
  } catch (e) {
    print('Error searching in Algolia: $e');
    return [];
  }
}
```

This strategy works well for **fast, repeated searches during the same session**,  
but does **not persist between app launches** since it lives only in memory.

You may also clear the cache if needed:

```dart
void clearCache({String? query}) {
  if (query != null) {
    _searchCache.remove(query);
  } else {
    _searchCache.clear();
  }
}
```

This caching approach to solve eventual connectivity issues:

- **Improves search performance** by avoiding duplicate network requests.
- **Reduces API usage** and speeds up UI updates for repeated queries.
- Is **simple and session-scoped** (not persisted on disk).
- Can be upgraded with a **custom LRU implementation** if memory management becomes a concern.

**App Behavior:**  

https://github.com/user-attachments/assets/47ea3108-281f-4ba1-81de-76d2491e2904



---

## Eventual Connectivity Scenario 6
<table style="border-collapse: collapse; width: 100%; border: 1px solid #ccc;">
  <tr>
    <td bgcolor="#4a86e8" style="color: white; padding: 10px; border: 1px solid #ccc;"><b>Id connectivity scenario</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">6</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>Event description</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">The user loads or queries messages from a chat they have previously viewed</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>System response</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">Messages are first loaded from local storage (Hive), providing an immediate response to the user, while in the background the system checks if there are new messages on the server (Firestore)</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Possible Antipatterns</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">1, 4, 9</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Caching + Retrieving strategy</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">5, 3</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Storage Type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">Local storage (Hive)</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Stored data type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">JSON documents serialized as key-value</td>
  </tr>
</table>

**Strategy Design:**  

```mermaid
sequenceDiagram
    participant User as User
    participant App as ChatScreen (Flutter)
    participant ChatService as ChatService
    participant Hive as Hive (Local Storage)
    participant Firestore as Firestore (optional)
    
    User->>App: Open ChatScreen
    App->>ChatService: Request chats
    ChatService->>Hive: Load chats from local storage
    
    alt Chats found in local storage
        Hive-->>ChatService: Return locally stored chats
        ChatService-->>App: Display stored chats
    else No chats found
        Hive-->>ChatService: No local data
        ChatService-->>App: Show empty state
    end

    Note over ChatService,Firestore: Background sync if connected
    ChatService->>Firestore: Fetch updated chats (if online)
    Firestore-->>ChatService: Return updated chats
    ChatService->>Hive: Update local storage
    ChatService-->>App: Refresh displayed chats

```

**Design Justification:**  
This feature ensures a seamless messaging experience even with intermittent or unavailable network connections. By initially loading chat messages from the local cache and then checking for updates in the background, the system guarantees instant display of messages while maintaining data consistency when the connection is restored.


**Implementation:**  

### 1. Loading chat conversations from local storage first

**(Located in `ChatService.dart`)**

When the user opens the ChatScreen, the app **first attempts to retrieve conversations stored in Hive**, calling this function in the chat service:

```dart
Future<List<ChatModel>> _loadCachedChats() async {
  final cachedChats = await _storage.getAllChats(); // Hive
  cachedChats.sort((a, b) => b.lastMessageTime!.compareTo(a.lastMessageTime!));
  return cachedChats;
}
```

- This method reads all previously persisted chats using `HiveChatStorage`.
- Conversations are sorted by the most recent `lastMessageTime`.
- The UI immediately displays locally stored conversations, even when offline.

---

### 2. Checking network connection and syncing with Firestore

**(Located in `ChatService.dart`)**

After loading local chats, the system verifies internet connectivity and optionally fetches fresh chats from Firestore:

```dart
_connectivityService.checkConnectivity().then((isConnected) {
  if (isConnected) {
    _firestore.collection('chats')
      .where('participants', arrayContains: currentUserId)
      .get(GetOptions(source: Source.server))
      .then((snapshot) async {
        final List<ChatModel> chats = await _processChatsSnapshot(snapshot);
        controller.add(chats);
        _setupChatRealTimeListener(controller, chats);
      });
  } else {
    controller.add(cachedChats); // Fallback to offline mode
  }
});
```

- If online, Firestore updates are fetched and later persisted into local storage.
- If offline, the app safely continues displaying the previously loaded chats.

---

### 3. Persisting updated chat data into Hive

**(Located in `HiveChatStorage.dart`)**

Every time new chat data is retrieved, it is serialized and stored persistently:

```dart
Future<bool> saveChat(ChatModel chat) async {
  final box = await _chatBox;
  await box.put(chat.id, jsonEncode(chat.toMap()));
  await _addChatToList(chat.id);
  return true;
}
```

- Chats are saved as JSON strings into Hive storage.
- `_addChatToList(chat.id)` ensures the list of available chats remains consistent.

---

### 4. Live synchronization using Streams

**(Located in `ChatScreen.dart`)**

The user interface automatically reacts to incoming updates through streams:

```dart
_chatSubscription = _chatService.getUserChats().listen((chats) {
  setState(() {
    _chats = chats;  // Flutter UI re-renders
  });
});
```

- Updates pushed through `StreamController<List<ChatModel>>` reflect immediately in the UI.
- This ensures both offline and online data are rendered with minimal delay.

---

### 5. Fallback when Firestore is unavailable

**(Located in `ChatService.dart`)**

When Firestore cannot be reached, the system cleanly falls back to the locally stored data:

```dart
if (!isConnected) {
  controller.add(cachedChats);  // Use local storage without errors
}
```

- This mechanism guarantees the chat feature remains fully operational offline.
- Users are never blocked from viewing previous conversations, maintaining a reliable user experience.



**App Behavior:**  
<img width="420" alt="Captura de pantalla 2025-04-25 a la(s) 9 53 44 p m" src="https://github.com/user-attachments/assets/da88b6ae-a324-46cf-a36a-e10afc81815d" />

It's not easy to show the difference between when it's connected and not, since we are loading every chat in local storage like Whatsapp does, and since whatsapp doesn't show any message saying that there is no internet (in the main screen) we decided also not to. But if a message is sent without wifi this will apear.

<img width="414" alt="Captura de pantalla 2025-04-25 a la(s) 9 57 58 p m" src="https://github.com/user-attachments/assets/752cbd7f-f814-4987-b647-92016d125e59" />

Then after the connection comes back it will be sent

<img width="454" alt="Captura de pantalla 2025-04-25 a la(s) 9 58 07 p m" src="https://github.com/user-attachments/assets/310e5f1d-794c-44fa-a009-2cfed907e99c" />


---

# Eventual Connectivity Scenario 7
<table style="border-collapse: collapse; width: 100%; border: 1px solid #ccc;">
  <tr>
    <td bgcolor="#4a86e8" style="color: white; padding: 10px; border: 1px solid #ccc;"><b>Id caching scenario</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">7</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>Event description</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">The user loads the product listings screen (ExploreScreen)</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;"><b>System response</b></td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center; padding: 10px; border: 1px solid #ccc;">The system immediately loads products from local storage cache first, displaying them to the user, while simultaneously checking for updated data from the server in the background</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Avoided Antipatterns</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">2 (Always Online), 4 (Lost Updates), 9 (No Caching)</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Caching + Retrieving strategy</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">Cache Then Falling Back To Network</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Storage Type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">3.b - Cache</td>
  </tr>
  <tr>
    <td bgcolor="#cfe2f3" style="padding: 10px; border: 1px solid #ccc;"><b>Stored data type</b></td>
    <td style="padding: 10px; border: 1px solid #ccc;">JSON documents with product data and locally cached images</td>
  </tr>
</table>

**Strategy Design:**  

```mermaid
sequenceDiagram
    participant User as User
    participant UI as UI (ExploreScreen)
    participant CacheService as ProductCacheService
    participant NetworkService as ProductService
    participant Storage as Local Storage
    participant Server as Firestore
    
    Note over UI,Storage: Cache-Aside Strategy
    
    User->>UI: Open ExploreScreen
    activate UI
    
    UI->>CacheService: loadFilteredProductsFromCache()
    activate CacheService
    CacheService->>Storage: Read cached products
    activate Storage
    Storage-->>CacheService: Return cached products (if any)
    deactivate Storage
    CacheService-->>UI: Return cached products
    deactivate CacheService
    
    UI-->>User: Display cached products immediately
    
    Note over UI,Server: Read-Through Strategy
    
    alt No cached products OR refresh requested
        UI->>NetworkService: fetchProductsByMajor()
        activate NetworkService
        NetworkService->>Server: Request filtered products
        activate Server
        Server-->>NetworkService: Return products
        deactivate Server
        NetworkService-->>UI: Return products
        deactivate NetworkService
        
        UI->>CacheService: saveFilteredProductsToCache(products)
        activate CacheService
        CacheService->>Storage: Write products to cache
        activate Storage
        Storage-->>CacheService: Cache write complete
        deactivate Storage
        
        Note over CacheService: Precache Images
        CacheService->>CacheService: precacheProductImage() for each product
        
        CacheService-->>UI: Cache save complete
        deactivate CacheService
        
        UI-->>User: Update UI with fresh data
    end
    
    deactivate UI
```

**Design Justification:**  
Providing a responsive and engaging browsing experience for users even without stable connectivity is essential. By loading products first from the local cache and updating them asynchronously in the background, the system minimizes perceived latency and guarantees that users always see relevant content while preserving bandwidth.

**Implementation:**  

First, inside the `ExploreScreen`, we attempt to **load personalized products from local cache**. If the cache is empty and the device is connected to the internet, we **refresh the data from the network**.

```dart
// explore_screen.dart

Future<void> _loadFilteredProductsFromCache() async {
  setState(() {
    _isLoadingFiltered = true; // Start loading state
  });

  // Attempt to load cached products from local storage
  final cachedProducts = await _cacheService.loadFilteredProducts();
  
  if (mounted) {
    setState(() {
      _filteredProducts = cachedProducts; // Immediately show cached products
      _isLoadingFiltered = false;
    });
  }
  
  // If no cached products and connected, refresh from server
  if (cachedProducts.isEmpty && _isConnected) {
    _refreshFilteredProducts(); // Background network refresh
  }
}
```

Then, if a network connection is available, we **refresh personalized products** by fetching from Firestore, **save them to cache**, and **update the UI** accordingly.

```dart
// explore_screen.dart

Future<void> _refreshFilteredProducts() async {
  if (_isLoadingFiltered || !_isConnected) return; // Avoid unnecessary calls

  setState(() {
    _isLoadingFiltered = true;
  });

  // Fetch latest personalized products from server
  final filteredProducts = await _productService.fetchProductsByMajor();
  
  // Save new data to local cache
  await _cacheService.saveFilteredProducts(filteredProducts);
  
  if (mounted) {
    setState(() {
      _filteredProducts = filteredProducts; // Update UI with fresh products
      _isLoadingFiltered = false;
    });
  }
}
```

Inside the `ProductCacheService`, we handle **storing** the list of personalized products **as JSON** into local cache, and we also **precache the main product images** to ensure a smooth experience when reopening the app offline.

```dart
// product_cache_service.dart

Future<void> saveFilteredProducts(List<ProductModel> products) async {
  final jsonList = products.map((p) => p.toJson()).toList();
  final jsonString = jsonEncode(jsonList);

  // Save JSON list into the local cache using CacheManager
  await _jsonCache.putFile(
    'filtered_products',
    utf8.encode(jsonString),
    fileExtension: 'json',
  );

  // Precache main images associated with each product
  await Future.wait(products.map((p) => _cacheImage(p.imageUrls.first)));
}
```

We also provide a method to **load the cached list of products**, by reading and decoding the locally stored JSON file.

```dart
// product_cache_service.dart

Future<List<ProductModel>> loadFilteredProducts() async {
  final fileInfo = await _jsonCache.getFileFromCache('filtered_products');

  if (fileInfo != null && await fileInfo.file.exists()) {
    final jsonString = await fileInfo.file.readAsString();
    final List<dynamic> list = jsonDecode(jsonString);
    return list.map((e) => ProductModel.fromJson(e)).toList(); // Return parsed product models
  }

  return [];
}
```

This way, the system ensures that:
- Users immediately see cached product data even without a network connection.
- Cached data is updated whenever connectivity is available.
- Images are precached to improve UX in offline mode.
- The cache is updated daily or upon manual refresh from the ExploreScreen.

**App Behavior:**  

https://github.com/user-attachments/assets/f213aacd-5fb7-448c-a6ba-c0b5d2444563



## 3. Business Questions (BQs)

- List of all BQs implemented for Sprint 3 (one per team member)
- Description of each BQ
- Implementation approach
- How these differ from Sprint 2 BQs

### Flutter
---
- **Type 3 BQ – Reviewing the wishlist feature's relevance:**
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

- **Type 1 BQ – Measuring search performance:**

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
## 4. Multi-threading/Concurrency Strategy

- Description of implementation
- Justification of approach
- Code examples
- New functionality implemented (if Sprint 2 features didn't require this)

### Flutter

---

**Implementation**

- The `compute` function was used to implement isolates in two key parts of the code. These implementations are designed to perform CPU-intensive tasks, such as processing data related to labels and orders, without blocking the main thread:

---

1. **Use of `compute` in the `generateRecommendations` function**

**Location:**

The `generateRecommendations` function uses `compute` to delegate order processing to an isolate. This is found in the following part of the code:

```dart
Future<List<String>> generateRecommendations(List<Map<String, dynamic>> orders) async {
  final result = await compute(_processOrders, orders);
  return result;
}
```

**Description:**

`compute` runs the `_processOrders` function in a separate isolate. The `_processOrders` function takes a list of orders as input and performs an analysis to count the frequency of labels associated with these orders.

**Justification:**

Label processing can be CPU-intensive, especially if the order list is large. By moving this task to an isolate, the main thread remains unblocked, ensuring a smooth and responsive user interface.

**Details of functions that use isolates**

1. **_processOrders**

- **What it does:**  
  - Counts the frequency of each tag in the orders.  
  - Sorts the tags by frequency in descending order.  

```dart

List<String> _processOrders(List<Map<String, dynamic>> orders) {
  final Map<String, int> labelCounts = {};

  for (var order in orders) {
    final labels = order['tags'] as List<dynamic>;
    for (var label in labels) {
      labelCounts[label] = (labelCounts[label] ?? 0) + 1;
    }
  }

  final sortedLabels = labelCounts.entries.toList()
    ..sort((a, b) => b.value.compareTo(a.value));

  return sortedLabels.map((entry) => entry.key).toList(); 
}


```

- **Why it uses an isolate:**  
  - If the list of orders is large, this processing can be CPU-intensive.  
  - Offloading it to an isolate improves the app's performance.

---

2. **Use of `compute` in the `extractUniqueLabels` function**

The `extractUniqueLabels` function also uses `compute` to delegate the processing of unique labels to an isolate. This is found in the following part of the code:

```dart

Future<List<String>> extractUniqueLabels(List<Map<String, dynamic>> recentOrders) async {
  return await compute(_extractLabelsFromRecentOrders, recentOrders);
}
```

**Description:**

`compute` runs the `_extractLabelsFromRecentOrders` function in a separate isolate. The `_extractLabelsFromRecentOrders` function takes a list of recent orders as input and extracts all the unique labels.

**Justification:**

Extracting unique labels from a list of orders may involve iterating through a large amount of data. By moving this task to an isolate, the app’s performance is enhanced by preventing the main thread from being blocked.

2. **_extractLabelsFromRecentOrders**

- **What it does:**

  - Extracts all tags from recent orders.

  - Removes duplicates using a Set.

  - Returns a list of unique tags.

```dart

List<String> _extractLabelsFromRecentOrders(List<Map<String, dynamic>> orders) {
  final List<String> labels = [];
  for (var order in orders) {
    final rawTags = order['tags'];
    if (rawTags is List) {
      labels.addAll(List<String>.from(rawTags));
    }
  }
  return labels.toSet().toList();
}

```

- **Why it uses an isolate:**

  - If the list of recent orders is large, iterating through all the tags can be intensive.

  - Moving this task to an isolate prevents blocking the main thread.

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

### Flutter

---

**Implementation:**

- Use of iOS's **Keychain** tool, which can store information locally in a secure fashion, denying access to that data to other Apps.
- Keychain stores the user's sent **login credentials**, so that, in case there is no way to access Firebase Auth, the user can still log in by using those same credentials, where the device checks that those match the ones in Keychain.

**Justification:**

- User credentials are extremely sensitive data, so, it is imperative for our strategy to save them locally to be as secure as possible.  This Keychain tool assures that type of security, just like the remote credential storage, which is firebase Auth. 
- Since it is unlikely for a user to attempt logging in with multiple user accounts, only the latest credential information used successfully to log in gets stored.

**Code Example:**

```dart

  Future<void> _attemptLogin(String email, String password) async {
  // First validate inputs
  if (email.isEmpty || password.isEmpty) {
    _showLoginError('Please enter both email and password');
    return;
  }

  try {
    // Try online login first with timeout
    final success = await _firebaseDAO.signIn(email, password)
      .timeout(const Duration(seconds: 10));
    
    if (success && mounted) {
      debugPrint('Online login successful');
      await BiometricAuthService.saveCredentials(email, password);
      Navigator.pushReplacementNamed(context, '/home');
      return;
    }
    //if it didn't get a return == true, attempt again using offline functionality
    _checkOfflineCredentials(email, password);
}



Future<void> _checkOfflineCredentials(String email, String password) async {
  try {
    debugPrint('Checking saved credentials for offline login');
    final savedCreds = await BiometricAuthService.getSavedCredentials();
    if (savedCreds['email'] == email && savedCreds['password'] == password) {
      if (mounted) {
        debugPrint('Offline login successful');
        Navigator.pushReplacementNamed(context, '/home');
        _showOfflineWarning();
      }
    } else {
      debugPrint('Offline login failed - credentials mismatch');
      _showLoginError('No internet connection and no matching saved credentials');
    }
  } catch (e) {
    debugPrint('Offline check error: $e');
    _showLoginError('Could not verify credentials offline');
  }
}
//Methods on the BiometricAuthService class

//getSavedCredentials returns a dictionary with only the key values of 'email' and 'password'
static Future<Map<String, String?>> getSavedCredentials() async {
    try {
      final email = await _secureStorage.read(key: _emailKey);
      final password = await _secureStorage.read(key: _passwordKey);
      return {'email': email, 'password': password};
    } catch (e) {
      print('Error reading credentials: $e');
      return {'email': null, 'password': null};
    }
  }

  static Future<void> saveCredentials(String email, String password) async {
    try {
      await _secureStorage.write(key: _emailKey, value: email);
      await _secureStorage.write(key: _passwordKey, value: password);
      print('Credentials saved successfully');
    } catch (e) {
      print('Error saving credentials: $e');
    }
  }

```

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

**Local image upload cache with image_cache**

image_cache table
Each time you initiate an upload (ref.putFile(uri)), you insert a record into this table with status "PENDING." When the upload finishes:

Update that record to "SUCCESS" (and save the download URL).

Or update it to "FAILED" if something went wrong.

State flow in the ViewModel
Your ExploreViewModel observes (repo.observeImageCacheEntries()) this table and emits an ImageUploadState when it detects a status change:

Pending → show "loading"

Success → build and publish the Product with the definitive URL

Failed → show an error message

Record cleanup
To prevent the table from growing indefinitely, after processing each SUCCESS or FAILED, you should delete the corresponding row by calling something like:

kotlin```
repo.clearImageCacheEntry(entry)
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

**Offline synchronization with pending_op**

pending_op table
Serves as a queue of pending operations (add to wishlist, mark product, create order, upload image). Each time the user performs an action, instead of sending it immediately to the network, you insert a row into pending_op with:

A type (WISHLIST, MARK_UNAVAILABLE, CREATE_ORDER, UPLOAD_IMAGE…)

A JSON payload containing the necessary data.

The creation date.

Periodic Worker (SyncWorker)
A CoroutineWorker from WorkManager reads all rows from pending_op, executes them against Firestore/Storage, and if successful, deletes the row. If it fails, it leaves the row to retry later.

Advantage:
The user can make changes offline and the system will push them when the network is back, without duplicating or losing operations.



---

### Flutter

---

**Connectivity Handling per Screen:**

| Screen/Feature           | Offline Behavior                    | Reconnection Behavior                    |
|--------------------------|--------------------------------------|------------------------------------------|
| Authentication Screen    | Compares entered credentials with the ones in Keychain, can log in if they match      | User can log in with different credentials, Keychain data gets updated |
| QR Scan Screen           | Stores locally on Hive the information regarding the delivered order | As soon as the device reconnects, it attempts to send an update request to the remote database to mark the orders on Hive as completed |
| QR Gen Screen            | Shows paid orders and the respective QR codes stored in cache  | Updates the cache with new, up-to-date order information |
| User Registry Screen     | Prevents the user from registering with a generic fallback.| Allows the user to attempt registry, having saved the registry data from the user |
| Explore Screen           | Shows the 'Recommended for You' products, which are stored in cache      | Updates the 'Recommended for You' and updates the cache   |
| Chat Detail Screen       | Latest messages are stored locally and shown to the user           | Allows older chats to be fetched, updates the local storage|

**Tech Used:**
- Hive key-value Database for local storage
- Keychain SQLite Database for local storage
- 'DefaultCacheManager' and 'shared_preferences' package for cache functionalities
- 'cached_network_image' package for image cache
- Network reconnection listener via `ConnectivityPlus` package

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

**Product listing loading and caching**

Room + DAO
You save products locally (ProductEntity) with a fetchedAt timestamp.

Cache TTL rule
When fetching products:

If the cache is “fresh” (last fetch < TTL, e.g., 1 hour), use it.

Otherwise, fetch from Firestore, save into Room, and return it.

Additional LruCache
For faster access to a specific product without hitting the local database every time.

### Flutter

---

**Implementation:**
- Data caching:
  - Already paid orders that can already be delivered via the QR scanning functionality are cached to allow for the product delivery workflow to work offline
  - Cached the most recent chat conversations on the Chat Detail Screen
- Image caching:
  - Used Cached_network_image to store the images of offered products in the Find & Offer screen, reducing the amount of online queries to get the images from their respective URLs.

**Justification:**
- Reduces unnecessary API calls and enhances perceived speed
- Ensures continuity of experience without network

**Memory Caching Example:**
```kotlin
class _QrGenerateState extends State<QrGenerate> {
  final cache = DefaultCacheManager();

// Auxiliary method to store data in cache
Future<void> _storeInCache(String key, Map<String, dynamic> data) async {
  try {
    final jsonString = json.encode(data);
    final bytes = Uint8List.fromList(utf8.encode(jsonString));
    await cache.putFile(key, bytes);
  } catch (e) {
    debugPrint("Error storing in cache: $e");
    throw e; 
  }
}

// Helper method to handle errors and fallback to cache
Future<void> _handleFetchError(String cacheKey) async {
  try {
    debugPrint("Attempting to load from cache...");
    final fileInfo = await cache.getFileFromCache(cacheKey);
    
    if (fileInfo != null ) {
      final jsonStr = await fileInfo.file.readAsString();
      final decoded = json.decode(jsonStr) as Map<String, dynamic>;

      if (mounted) {
        setState(() {
          _productsWithHashes = decoded.cast<String, Map<String, dynamic>>();
          _isLoading = false;
        });
      }
      debugPrint("Loaded products from cache");
      return;
    }
  ...
  }
}

```

**Image Caching Example (CachedNetworkImage):**
| Example of the use of the CachedNetworkImage wrapper that allows the visualization of images while offline on the Find & Offers screen
```dart
child: SizedBox(
                    height: 120,
                    width: double.infinity,
                    child: CachedNetworkImage(
                      imageUrl: offer.image, // URL de la imagen
                      placeholder: (context, url) => const Center(
                        child: CupertinoActivityIndicator(),
                      ), // Indicador de carga
                      errorWidget: (context, url, error) => const Center(
                        child: Icon(
                          CupertinoIcons.photo,
                          size: 40,
                          color: CupertinoColors.systemGrey,
                        ),
                      ), // Icono en caso de error
                      fit: BoxFit.cover,
                    ),
                  ),
                ),
```

### Ethics Video

https://youtu.be/XCGes46x94o