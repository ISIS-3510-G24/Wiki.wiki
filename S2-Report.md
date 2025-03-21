# **1. Business Questions (BQs)**  

This section outlines the key business questions (BQs) being addressed in this sprint, their classification and the tools used to analyze them. These questions are essential for improving **performance, stability and user engagement** within the UniMarket platform.  

---

## Flutter

## **BQ1: What is the average response time for login and how does it fluctuate during peak hours?**  

### **Type:** 1
### **Tool:** Firebase Performance  

### **Rationale:**  
To ensure a **smooth and efficient search experience**, we will track the **average login time** of users across all sessions. By **monitoring fluctuations during peak hours**, we can identify **bottlenecks** that could degrade the user experience and take informed decisions to make our service better.  

**Implementation:**  
- We integrated **Firebase Performance Monitoring** to **track response times** for user login times.  
- Performance data will be segmented by **time of day** to analyze trends during high-traffic periods.  
- If significant slowdowns are detected, optimizations such as **caching, indexing, or backend scaling** will be prioritized.  

---

## **BQ2: What is the average crash rate per 100 sessions, and does it vary by OS version?**  

### **Type:** 1
### **Tool:** Firebase Crashlytics  

### **Rationale:**  
Ensuring app stability across different devices and OS versions is critical for **user retention**. By analyzing **crash rates per 1,000 sessions**, we can identify device- or OS-specific patterns and prioritize **bug fixes** where they matter most.  

**Implementation:**  
- **Firebase Crashlytics** will track crash occurrences and segment them by **device type** and **OS version**.  
- We will investigate high-crash areas and **fix bugs** that disproportionately affect certain user groups.  
- The goal is to reduce the crash rate and improve the app’s overall **stability and reliability**.  

---

## **BQ3: When do users browse or purchase products most frequently?**  

### **Type:** 2
### **Tool:** Firebase In-App Messaging  

### **Rationale:**  
Understanding peak **browsing and purchasing hours** allows UniMarket to optimize **notifications, promotions, and engagement strategies**. If users are most active during specific time windows, we can **adjust marketing efforts** to **increase conversions** and **boost engagement**.  

**Implementation:**  
- **Firebase Analytics** will log user activity related to **product views and purchases**.  
- **Firebase In-App Messaging** will be used to send notifications or promotions **during peak hours** to increase engagement.  
- If trends indicate **higher evening activity**, we may schedule promotions accordingly to **maximize impact**.  

---

## **BQ4: Which product categories have fewer active listings, sales and search filter usage?**

### **Type:** 3
### **Tool:** Firestore Database

### **Rationale:**  
This question helps us as developers find effectvely which niches are created from our userbase, as the amount of products created, purchased or searched gives us an indication on which labels are the least used, and could be reconsidered to be changed to labels that work alongside what the users want.
  

**Implementation:**  
- **Firestore Database** will update the specific documents that store the amount of times any user has uploaded a product with a specific label, any time a user has purchased a product with a specific label, or used the filters to search by label.
- **The data will be segmented** by user actions, being product creation, purchasing or search
- The analysis will be used by the developers to check which labels have the most usage and which ones the least, and this information will be useful to make the decisions regarding which labels are worth leaving and which ones are not used by the current userbase.

## Kotlin

## **BQ1: What is the impact of our time-based re-engagement notifications on user retention?**

### **Type:** 4  
### **Tool:** Firebase Analytics  

### **Rationale:**  
This question evaluates the effectiveness of our re-engagement notifications on a message displayed at specific intervals of time which reminds users to check the app the following day. By tracking how many users view and interact with this notification, we can assess whether it successfully drives its purpose and increases overall retention, without being intrusive with their privacy. The insights gained will help refine the notification timing and content to ensure optimal impact on user engagement.

**Implementation:**  
- **Firebase Analytics** will track events related to the display and interaction with the re-engagement notification.  
- **Data will be segmented** by user demographics, device type, and the time of interaction to reveal trends in re-engagement.  
- The analysis will guide adjustments to our notification strategy and ensuring that timely reminders effectively boost user retention and overall app usage.

---

## **BQ2: What is the average response time for login and how does it fluctuate during peak hours?**

### **Type:** 1  
### **Tool:** Firebase Performance  

### **Rationale:**  
To ensure a **smooth and efficient login experience**, we will track the **average login time** of users across all sessions. By **monitoring fluctuations during peak hours**, we can identify **bottlenecks** that could degrade the user experience and take informed decisions to optimize our service.

**Implementation:**  
- We integrated **Firebase Performance Monitoring** to **track response times** for user login times.
- Performance data will be segmented by **time of day** to analyze trends during high-traffic periods.
- If significant slowdowns are detected, optimizations such as **caching, indexing, or backend scaling** will be prioritized.

---

## **BQ3: What is the average crash rate per 1,000 sessions, and does it vary by device type or OS version?**

### **Type:** 1  
### **Tool:** Firebase Crashlytics  

### **Rationale:**  
Ensuring app stability across different devices and OS versions is critical for user retention. By analyzing the **crash rate per 1,000 sessions** and segmenting the data by device type and OS version, we can identify **patterns** and prioritize fixes for issues that disproportionately affect certain user groups.

**Implementation:**  
- Firebase Crashlytics automatically tracks crashes along with detailed device information.
- We enhanced the reporting by setting **custom keys** (such as OS version and device model) to better segment crash data.
- Crash data will be analyzed relative to session counts (obtained from Firebase Analytics) to calculate the crash rate and identify trends for targeted improvements.

---

## **BQ4: Which communication methods do users prefer when interacting with buyers or sellers, and how does this impact engagement on the platform?**

### **Type:** 3  
### **Tool:** Firebase Analytics & In-App Messaging  

### **Rationale:**  
To optimize user interactions, it is essential to understand which **communication channels** (e.g., in-app chat vs. external messaging apps) are most frequently used by our users. By tracking the **usage frequency** of each method, we can evaluate their impact on **engagement and transaction success**, enabling us to focus on the most effective communication methods.

**Implementation:**  
- We integrated **Firebase Analytics** to log events when users select a communication method, such as tapping the **Chat** option in the bottom navigation bar.
- Analytics data will be segmented by **communication method** to identify trends and compare usage across different channels.
- **Firebase In-App Messaging** can be used to deliver targeted messages and promotions during peak engagement periods, further enhancing user interaction.


# 2. Analytics Pipeline (AP)

## General Description

The analytics pipeline is the flow through which all data generated by our application is collected, processed, transformed, stored, and finally visualized. This pipeline allows us to convert user interactions and other data into actionable insights to continuously improve our application.

## Pipeline Architecture

```mermaid
flowchart LR
    A[User] -->|Interactions| B[Mobile App]
    B -->|Events & Metrics| C[Firebase Analytics]
    C -->|Real-time Data| D[Google Analytics Dashboard]
    C -.->|Future Integration| E[Custom Backend]
    E -.->|Data API| F[Custom Dashboard]
    
    %% Data Sources
    G[Device Logs] -->|Errors & Diagnostics| B
    H[Sensors] -->|Contextual Data| B
    
    %% Types of Data Collected
    I[User Data] -.->|Collection| B
    J[Performance Metrics] -.->|Monitoring| B
    K[Navigation Events] -.->|Tracking| B
```

### Phase 1 (Current Sprint)
- **Data Collection**: We capture data directly from the mobile app, including:
  - User interactions (clicks, navigation, session time)
  - Performance metrics (load times, resource usage)
  - Errors and crashes
  - Contextual data (location, device type)
  
- **Processing with Firebase Analytics**: All events are sent to Firebase Analytics where they are automatically processed and aggregated.
  
- **Visualization**: We use the standard Google Analytics dashboard to visualize and analyze the data.

### Phase 2 (Future Sprints)
- **Custom Backend**: We will develop our own backend that will receive data from Firebase Analytics.
  
- **Custom Dashboard**: We will create a web page with a custom dashboard that will offer:
  - Metrics specific to our business model
  - Automated reports
  - Custom alerts
  - Visualizations tailored to our KPIs

## Technical Implementation

We recolect data with custom trigger events like this:
```javascript
// Example code for sending events to Firebase Analytics
analytics.logEvent('button_click', {
  item_id: 'login_button',
  screen_name: 'login_screen',
  user_type: 'new_user'
});
```

## Types of Data Collected

| Category | Examples | Purpose |
|----------|----------|---------|
| Behavior | Navigation, clicks, screen time | Understand usage patterns |
| Performance | Load times, memory usage | Optimize performance |
| Conversion | Purchases, registrations, activations | Measure business goals |
| Technical | OS version, device model | Prioritize development |
| Errors | Crashes, exceptions | Improve stability |

## Current Status and Next Steps

For this sprint, we implemented a Firebase Analytics integration and ensured that we are capturing all key events. We are using the standard Google Analytics dashboard for analysis. However, in upcoming sprints, we will begin development of the custom backend and our own dashboard, which will give us greater control over our data and allow us to create visualizations more relevant to our business.

## Privacy Considerations

- All data is anonymous by default
- We implement explicit consent for sensitive data
- We comply with regulations such as GDPR and CCPA
- Sensitive data is encrypted

This pipeline provides us with the foundation for data-driven decision-making, allowing us to better understand our users and continuously improve our application.

##### 1. Granular Data Collection
- By capturing detailed events and user interactions as discrete data points, the pipeline preserves the granularity necessary for deep analysis.
- Separating core events from general usage metrics ensures a clear focus on key performance indicators.

##### 2. Query Optimization and Aggregation
- The structure of the analytics pipeline enables fast lookups and aggregations like:
  - Having all user interactions for a specific feature.
  - Computing average response times or error rates without overloading the system.
- Optimized queries reduce latency and enhance real-time data processing.

##### 3. Scalability and Cost Management
- The pipeline is designed to scale horizontally, accommodating large volumes of data while maintaining performance.
- Utilizing batch processing and on-demand aggregation techniques helps keep processing costs manageable.


# 3. Architectural Design (AD)

## Database

This Firestore database schema is structured to efficiently manage a marketplace application, allowing users to sell, buy, and interact with products. Below is a detailed breakdown of each collection and subcollection, along with the reasoning behind the design choices.

```mermaid
graph TD
  subgraph users Collection
    US[uid: string; 
    displayName: string; 
    email: string; 
    profilePicture: string; 
    bio: string; 
    createdAt: timestamp; 
    updatedAt: timestamp; 
    ratingAverage: number; 
    reviewsCount: number]
  end

  subgraph wishlist Subcollection
    UW[productID: string; addedAt: timestamp]
  end

  subgraph reviews Subcollection
    UR[reviewerID: string; 
    rating: number; 
    comment: string; 
    createdAt: timestamp]
  end

  subgraph products Collection
    P[productID: string; 
    type: string; 
    title: string; 
    description: string; 
    price: number; 
    sellerID: string; 
    imageUrls: array of string; 
    status: string; 
    createdAt: timestamp; 
    updatedAt: timestamp; 
    likedBy: array of string; 
    classId: string optional; 
    majorId: string optional]
  end

  subgraph subGraph4["offers Collection"]
    PO[offerID: string; 
    sellerID: string; 
    offerDetails: string; 
    createdAt: timestamp]
  end

  subgraph orders Collection
    O[orderID: string; 
    productID: string; 
    buyerID: string; 
    sellerID: string; 
    price: number; 
    orderDate: timestamp; 
    status: string]
  end

  subgraph classes Collection
    C[classId: string; 
    className: string; 
    majorId: string; 
    createdAt: timestamp]
  end

  subgraph majors Collection
    M[majorId: string; 
    majorName: string; 
    description: string; 
    createdAt: timestamp]
  end

  %% Relaciones
  US -- "contiene" --> UW
  US -->|"tiene subcoleccion"| UR
  P -->|"si type es ask_offer, tiene referencia"| PO
  P -- "opcional: classId referencia" --> C
  C["name: string; <br>major: string;<br>image: string;"] -- "asocia su majorId" --> M["    name: string; <br>    description: string; "]
  O -- "refiere a producto (productID)" --> P["productID: string; <br>    type: string; <br>    title: string; <br>    description: string; <br>    price: number; <br>    sellerID: string; <br>    imageUrls: array of string; <br>    status: string; <br>    createdAt: timestamp; <br>    updatedAt: timestamp; <br>    likedBy: array of string; <br>    classId: string optional; <br>    majorId: string optional<br>    labels: array of string;"]
  O["orderID: string; <br>    productID: string; <br>    buyerID: string; <br>    sellerID: string; <br>    price: number; <br>    orderDate: timestamp; <br>    status: string<br>    hash: string"] -- "involucra usuarios (buyerID y sellerID)" --> US

	style subGraph5 fill:#5ba8e1
    style subGraph0 fill:#5ba8e1 
    style subGraph7 fill:#5ba8e1 
    style subGraph6 fill:#5ba8e1
    style subGraph4 fill:#5ba8e1
    style subGraph3 fill:#5ba8e1
    style subGraph2 fill:#5ba8e1
    style subGraph1 fill:#5ba8e1
	subGraph7
```

This database schema **balances performance, flexibility, and usability**, ensuring:
- **Users can easily navigate the marketplace** (wishlist, reviews).
- **Orders are securely tracked** with buyer/seller references.
- **Products can be categorized** based on academic disciplines.
- **Firestore queries remain optimized** to reduce costs.

This setup provides a **future-proof** structure for an expanding marketplace, supporting **growth, analytics, and secure transactions**.

#### Rationale
- **Academic Context:** Helps users find products **relevant to their studies**.
- **Better Filtering:** Users can explore listings based on **their major or classes**.

##### 1. Subcollections for Efficiency
- By storing **wishlist** and **reviews** as **subcollections**, we avoid bloating the main user document.
- Orders are **kept separate** from products, ensuring **clear separation of concerns**.

##### 2. Firestore Query Optimization
- The structure enables **fast lookups**, for example:
  - Having all **products for a user**.
  - Fetching a **seller’s rating** without loading other user details.

##### 3. Scalability and Performance
- The schema **avoids deep nesting**, keeping most collections at the **root level** for **faster access**.
- Using **subcollections only when needed** (like `wishlist` & `reviews`) keeps read/write costs **manageable**.


## Flutter

### 1. Factory Pattern
The **Factory Pattern** is applied to create a **floating action button (FAB)** that can be easily instantiated with different parameters such as **button text** and **destination screen**. This approach allows for a modular and reusable UI component, reducing code duplication.

```mermaid
classDiagram
    class ExploreScreen {
        +build(context) Widget
    }

    class FloatingActionButtonFactory {
        +buttonText : String
        +destinationScreen : Widget
        +build(context) Widget
    }

    class Widgets {
        <<Folder>>
    }

    class Buttons {
        <<Folder>>
    }

    class Tabs {
        <<Folder>>
    }

    ExploreScreen --> FloatingActionButtonFactory : Uses
    Tabs --> ExploreScreen
    Widgets --> Buttons
    Buttons --> FloatingActionButtonFactory

   style Widgets fill:#4a90e2,stroke:#004080,stroke-width:2px,color:#fff
    style Buttons fill:#4a90e2,stroke:#004080,stroke-width:2px,color:#fff
    style Tabs fill:#4a90e2,stroke:#004080,stroke-width:2px,color:#fff

    style FloatingActionButtonFactory fill:#ff4d4d,stroke:#800000,stroke-width:2px,color:#fff

    style ExploreScreen fill:#4CAF50,stroke:#1B5E20,stroke-width:2px,color:#fff

```

#### Rationale
- It simplifies the creation of **custom FABs** with different labels and navigation targets.
- Encourages **code reusability**, avoiding redundant button code across screens.
- Enhances **maintainability** by centralizing the logic for creating buttons.

### 2. Separation of Concerns (SoC)
<table>
  <tr>
    <td style="vertical-align: top; width: 50%;">
      <p>The project also follows the <strong>Separation of Concerns (SoC)</strong> design principle by organizing UI components into separate folders like:</p>
      <ul>
        <li><code>widgets/buttons/</code> contains reusable button components.</li>
        <li><code>screens/tabs/</code> contains individual screen implementations for each tab.</li>
      </ul>
    </td>
    <td style="text-align: center; width: 50%;">
      <img src="https://github.com/user-attachments/assets/f75361c7-b735-41ec-958c-bef22041518a" width="336" alt="Project Structure">
    </td>
  </tr>
</table>

#### Rationale
This structure ensures that all components are designed independently and can be reused across multiple screens and keeps a clean architecture because each component has a <strong>single responsibility</strong>, making debugging and updates more manageable.

### 3. DAO (Data Access Object)

The DAO (Data Access Object) Pattern is applied in UniMarket to abstract the interaction with Firebase. Instead of directly calling Firebase services across the app, the FirebaseDAO centralizes all authentication and database operations.

```mermaid
classDiagram
    class FirebaseDAO {
        +signIn(email: String, password: String) bool
        +getCurrentUser() User?
        +getCurrentUserId() String?
        +getAllProducts() List<Map<String, dynamic>>
        +getProductsForCurrentSELLER() Map<String, Map<String, dynamic>>
        +getProductsForCurrentBUYER() Map<String, String>
        +updateOrderStatusDelivered(orderId: String, hashConfirm: String) void
        +updateOrderStatusPurchased(orderId: String) void
    }

    class FirebaseFirestore {
        +collection(name: String) CollectionReference
    }

    class FirebaseAuth {
        +currentUser : User?
        +signInWithEmailAndPassword(email: String, password: String) Future<UserCredential>
    }

    class Data {
        <<Folder>>
    }

    class Services {
        <<Folder>>
    }

    class Models {
        <<Folder>>
    }

    class Screens {
        <<Folder>>
    }

    FirebaseDAO --> FirebaseFirestore : Uses
    FirebaseDAO --> FirebaseAuth : Uses
    Data --> FirebaseDAO
    Services --> FirebaseDAO
    Models --> Data
    Screens --> Services

    %% Estilos aplicados
    style FirebaseDAO fill:#B58E6A,stroke:#6D4C41,stroke-width:2px,color:#fff
    style FirebaseFirestore fill:#A7C7E7,stroke:#005792,stroke-width:2px,color:#fff
    style FirebaseAuth fill:#A7C7E7,stroke:#005792,stroke-width:2px,color:#fff

    style Data fill:#D1BDAA,stroke:#8D6E63,stroke-width:2px,color:#fff
    style Services fill:#D1BDAA,stroke:#8D6E63,stroke-width:2px,color:#fff
    style Models fill:#D1BDAA,stroke:#8D6E63,stroke-width:2px,color:#fff
    style Screens fill:#D1BDAA,stroke:#8D6E63,stroke-width:2px,color:#fff

```

#### Rationale
The decision to implement the DAO pattern is driven by the need for a structured and modular architecture in handling Firebase operations. Placing all Firebase interactions within FirebaseDAO ensures that UI components and business logic remain independent of direct database calls. This separation prevents Firebase-specific code from being scattered across the application and it allows easy refactoring or replacement of Firebase with another database solution without modifying the business logic. By centralizing database operations in a dedicated class we ensure that all data-related operations (authentication, queries, updates) are in one place, reducing redundancy. Also, since direct access to Firebase from multiple parts of the application increases the risk of inconsistent queries and security vulnerabilities, the DAO pattern ensures that all database interactions go through a single controlled interface and it allows future enhancements like caching or additional validation checks within FirebaseDAO (much simpler).

### 4. Model-View-Controller (MVC) Architecture

The project follows the **Model-View-Controller (MVC)** architectural pattern to ensure a clean separation of concerns between data management, UI rendering, and business logic. This pattern is particularly useful for **iOS development** since it aligns well with Apple's architectural recommendations and promotes maintainability. 

- **DAO (`data/`)** handles **direct database interactions**, abstracting raw Firestore queries.
- **Model (`models/`)**  
  Defines the structure of the data and handles serialization/deserialization from Firestore.
  - Example: `ProductModel` represents a product with properties like `name`, `price`, and `imageUrl`.
- **View (`screens/`)**  
  Contains UI components responsible for displaying data and capturing user input.
  - Example: `ExploreScreen` renders product listings but does not handle data fetching directly.
- **Controller (`services/`)**  
  Manages data flow between models and views, fetching and updating data as needed.
  - Example: `ProductService` retrieves product data from Firestore and converts it into `ProductModel`.

<table>
  <tr>
    <td>
      <p>While <strong>MVC</strong> structures the app into three core layers (<strong>Model, View, Controller</strong>), <strong>DAO (Data Access Object)</strong> serves as an abstraction layer within the <strong>Model</strong> or <strong>Service</strong> layer. It encapsulates direct database operations, ensuring that the app adheres to the <strong>Single Responsibility Principle</strong> by separating data persistence from business logic.</p>
    </td>
    <td>
      <img width="311" alt="MVC-DAO Diagram" src="https://github.com/user-attachments/assets/3690b7c9-efed-4d3f-b930-e9a041a65be4" />
    </td>
  </tr>
</table>


```mermaid
classDiagram
    class ProductModel {
        +id: String
        +name: String
        +description: String
        +price: int
        +quantity: int
        +availability: int
        +characteristics: List<String>
        +imageUrl: String
        +views: int
        +classId: int
        +fromFirestore(data: Map<String, dynamic>, id: String) ProductModel
    }

    class FirebaseDAO {
        +signIn(email: String, password: String) bool
        +getAllProducts() List<Map<String, dynamic>>
        +getProductsForCurrentSELLER() Map<String, Map<String, dynamic>>
        +getProductsForCurrentBUYER() Map<String, String>
        +updateOrderStatusDelivered(orderId: String, hashConfirm: String) void
        +updateOrderStatusPurchased(orderId: String) void
    }

    class ProductService {
        +fetchProducts() List<ProductModel>
    }

    class ExploreScreen {
        +build(context) Widget
    }

    class Data {
        <<Folder>>
    }

    class Models {
        <<Folder>>
    }

    class Screens {
        <<Folder>>
    }

    class Services {
        <<Folder>>
    }

    FirebaseDAO --> FirebaseFirestore : Uses
    ProductService --> FirebaseDAO : Uses
    ProductService --> ProductModel : Converts
    ExploreScreen --> ProductService : Calls
    Data --> FirebaseDAO
    Models --> ProductModel
    Services --> ProductService
    Screens --> ExploreScreen

    %% Estilos aplicados
    style FirebaseDAO fill:#FFC857,stroke:#D19A24,stroke-width:2px,color:#000
    style ProductService fill:#77DD77,stroke:#4CAF50,stroke-width:2px,color:#000
    style ProductModel fill:#FF6961,stroke:#C23B22,stroke-width:2px,color:#fff
    style ExploreScreen fill:#84C1FF,stroke:#4A90E2,stroke-width:2px,color:#000

    style Data fill:#FFDD99,stroke:#D19A24,stroke-width:2px,color:#000
    style Models fill:#FF928B,stroke:#C23B22,stroke-width:2px,color:#fff
    style Screens fill:#84C1FF,stroke:#4A90E2,stroke-width:2px,color:#fff
    style Services fill:#A0D995,stroke:#4CAF50,stroke-width:2px,color:#000

```

---

Even though **MVC** structures the app, it does not dictate **how data is retrieved** from the database. This is where **DAO complements MVC**:

- Instead of writing raw Firestore queries in **ProductService**, the **FirebaseDAO** centralizes all database-related logic.
- This makes it easier to switch databases (e.g., from Firestore to SQL) without modifying the service layer.
- **Without DAO:** The service layer (`ProductService`) would handle **both** Firestore queries and data processing.
- **With DAO:** The service layer only **processes data** while DAO **fetches raw data** from Firestore.

#### Summary
- **DAO** = Low-level **data access** (queries, updates, transactions).
- **Service** = High-level **business logic** (data transformations, validation).
- **Model** = **Data representation**.
- **View** = **UI rendering**.

### Rationale
- **Better organization** (data access vs. processing vs. UI)  
- **Code reusability** (multiple services using the same DAO methods)  
- **Database flexibility** (can replace Firestore with another DB)  
- **Easier debugging & testing** (database logic is isolated)  

This hybrid architecture (MVC-DAO) makes the app **scalable, maintainable, and future-proof**.

### **5. Singleton (Themes)**
The **Singleton Pattern** is applied in the **App Colors** system to ensure a **single instance of the theme configuration** is used throughout the application. 


<table>
  <tr>
    <td style="vertical-align: top; padding: 10px;">
      <p>This approach prevents multiple instances of color configurations and ensures global consistency across all UI components.
      </p>
    </td>
    <td style="padding: 10px;">
      <img width="348" alt="App Colors Structure" 
           src="https://github.com/user-attachments/assets/07096353-3fc4-4543-80ea-203c99dcc849" />
    </td>
  </tr>
</table>

 <p>The <code>app_colors.dart</code> file centralizes theme-related configurations such as 
        <strong>primary colors, highlights, and UI consistency</strong>. 
        Instead of defining colors separately in each widget, the app references a 
        <strong>single shared instance</strong> of <code>AppTheme</code>.
</p>

```mermaid
classDiagram
    class AppColors {
        +primaryBlue : Color
        +lightGreyBackground : Color
        +transparentGrey : Color
    }

    class Theme {
        <<Folder>>
    }

    class Widgets {
        <<Folder>>
    }

    class Screens {
        <<Folder>>
    }

    class Services {
        <<Folder>>
    }

    Widgets --> AppColors : Uses
    Screens --> AppColors : Uses
    Services --> AppColors : Uses
    Theme --> AppColors

    style AppColors fill:#66B7F0,stroke:#004080,stroke-width:2px
    style Theme fill:#8A6BBE,stroke:#4B0082,stroke-width:2px
    style Widgets fill:#F4A261,stroke:#B5651D,stroke-width:2px
    style Screens fill:#E9C46A,stroke:#B08968,stroke-width:2px
    style Services fill:#2A9D8F,stroke:#1B6B6A,stroke-width:2px
```

### Rationale
- **Ensures Global Consistency:** The UI elements across different screens and widgets use a single source of truth for colors.
- **Improves Maintainability:** Any modification to colors can be made in one place (`app_colors.dart`), reducing redundancy.
- **Reduces Memory Usage:** Avoids creating multiple instances of the theme configuration, following the **Singleton Pattern**.
- **Encapsulates Theme Logic:** The class provides methods like `AppTheme.primaryColor()` to keep color management **modular and structured**.


### **Summary**
1. **Singleton Instance**  
   - `AppColors` ensures that only one instance of `AppTheme` exists.
   - When calling `AppColors.primaryColor()`, it always retrieves the same instance.

2. **Theme Accessibility**  
   - `Widgets`, `Screens`, and `Services` access the theme through `AppTheme`.
   - The **Theme Folder** encapsulates theme-related logic.

3. **Encapsulation of UI Styling**  
   - The **primary color, background, highlights**, and **text colors** are defined in a single location.

With this approach, **UI components can remain independent** while still using a **centralized theme configuration**, ensuring flexibility and maintainability, and mantains a consistency in the UI.


## Kotlin

### 1. Observer Pattern

The Observer Pattern is used in the FindOfferScreen to automatically update UI elements when state changes occur. In this implementation the functions use state management methods to observe and react to changes.

```mermaid
classDiagram
    class FindOfferScreen {
        +showBadNewsDialog : Boolean
        +showGreetingBanner : Boolean
        +isSearchVisible : Boolean
        +searchText : String
        +build() : Widget
    }

    class StateManager {
        +mutableStateOf(value: T) : State<T>
        +remember() : State<T>
        +LaunchedEffect(trigger: Any) : Unit
    }

    class AlertDialog {
        +onDismissRequest() : Unit
        +title : String
        +text : String
        +confirmButton : Button
    }

    class TopBarWithSearch {
        +build() : Widget
    }

    class ProductCard {
        +build() : Widget
    }

    FindOfferScreen --> StateManager : Observes
    FindOfferScreen --> AlertDialog : Displays
    FindOfferScreen --> TopBarWithSearch : Uses
    FindOfferScreen --> ProductCard : Renders

    style StateManager fill:#ffcc00,stroke:#e68a00,stroke-width:2px,color:#000
    style AlertDialog fill:#ff4d4d,stroke:#800000,stroke-width:2px,color:#fff
    style TopBarWithSearch fill:#4a90e2,stroke:#004080,stroke-width:2px,color:#fff
    style ProductCard fill:#4a90e2,stroke:#004080,stroke-width:2px,color:#fff
    style FindOfferScreen fill:#4CAF50,stroke:#1B5E20,stroke-width:2px,color:#fff


```

#### Rationale
- **Dynamic Updates:** UI components automatically react to state changes without manual intervention.
- **Decoupled Architecture:** The state management is separated from the UI and enhancing reusability and maintainability.
- **Simplified Communication:** By using observer methods, the UI listens for changes and updates accordingly and providing a smoother user experience.


### 2. Command Pattern

The Command Pattern encapsulates a request as an object and decoupling the sender of the request from its receiver. In our mobile app this pattern is applied to handle user actions and allowing commands to be listed, executed, or even undone without altering the UI components.

```mermaid
classDiagram
    class ProductCard {
        +onClick() void
    }
    class CommandInvoker {
        +executeCommand(cmd: Command) void
    }
    class BuyCommand {
        +execute() void
    }
    class SearchCommand {
        +execute() void
    }
    class Command {
        <<interface>>
        +execute() void
    }

    ProductCard --> CommandInvoker : sends command
    CommandInvoker --> Command : executes
    BuyCommand ..|> Command
    SearchCommand ..|> Command

    style ProductCard fill:#4CAF50,stroke:#1B5E20,stroke-width:2px,color:#fff
    style CommandInvoker fill:#4a90e2,stroke:#004080,stroke-width:2px,color:#fff
    style BuyCommand fill:#ff4d4d,stroke:#800000,stroke-width:2px,color:#fff
    style SearchCommand fill:#ff4d4d,stroke:#800000,stroke-width:2px,color:#fff


```

#### Rationale
- **Encapsulation:** Actions are encapsulated as command objects and allowing for flexible management of requests.
- **Decoupling:** The UI component does not need to know the details of the action, as it simply sends a command to the invoker.
- **Extendibility:** It facilitates features like undo/redo and command listing and promoting modularity and enhancing user experience.

### 3. Template Method Pattern

The Template Method Pattern is used to define the skeleton of an algorithm in an abstract base class, with the posibility of allowing subclasses to override specific steps without changing the overall algorithm structure. This approach ensures consistency while permitting customization for different behaviors

```mermaid
classDiagram
    class AbstractProductScreen {
        +buildUI() Widget
        #setupHeader() void
        #setupContent() void
        #setupFooter() void
    }
    class ConcreteProductScreen {
        +buildUI() Widget
        +setupHeader() void
        +setupContent() void
        +setupFooter() void
    }
    AbstractProductScreen <|-- ConcreteProductScreen

    style AbstractProductScreen fill:#ffcc00,stroke:#ff9900,stroke-width:2px,color:#000
    style ConcreteProductScreen fill:#4CAF50,stroke:#1B5E20,stroke-width:2px,color:#fff

```

#### Rationale

- **Consistency:** Provides a consistent structure for building screens by defining the overall algorithm in a base class.
- **Customization:** Allows subclasses to override specific steps to adapt the UI without changing the framework.
- **Reusability and Maintainability:** Centralizes the common logic in the abstract class and reducing code duplication and making future modifications easier.

### 4. Model-View-View Model (MVVM) Architecture

The MVVM (Model-View-ViewModel) pattern separates the user interface view from the business logic and data model by introducing a ViewModel layer. The ViewModel exposes observable state to the View and interacts with the Model or Repository to fetch data.


```mermaid
classDiagram
    class ProductModel {
        +id: String
        +name: String
        +description: String
        +price: Int
        +imageUrl: String
        +fromJson(data: Map<String, Any>): ProductModel
    }
    class ProductRepository {
        +fetchProducts(): List<ProductModel>
    }
    class ProductViewModel {
        +products: StateFlow<List<ProductModel>>
        +loadProducts(): Unit
    }
    class ExploreScreen {
        +build(context): Widget
    }

    ProductViewModel --> ProductRepository : Uses
    ExploreScreen --> ProductViewModel : Observes
    ExploreScreen --> ProductModel : Displays

    class Data {
      <<Folder>>
    }
    class Models {
      <<Folder>>
    }
    class Screens {
      <<Folder>>
    }
    class ViewModels {
      <<Folder>>
    }

    Data --> ProductRepository
    Models --> ProductModel
    ViewModels --> ProductViewModel
    Screens --> ExploreScreen

    style ProductModel fill:#FF928B,stroke:#C23B22,stroke-width:2px,color:#fff
    style ProductRepository fill:#FFC857,stroke:#D19A24,stroke-width:2px,color:#000
    style ProductViewModel fill:#A0D995,stroke:#4CAF50,stroke-width:2px,color:#000
    style ExploreScreen fill:#84C1FF,stroke:#4A90E2,stroke-width:2px,color:#000

    style Data fill:#FFDD99,stroke:#D19A24,stroke-width:2px,color:#000
    style Models fill:#FF928B,stroke:#C23B22,stroke-width:2px,color:#fff
    style Screens fill:#84C1FF,stroke:#4A90E2,stroke-width:2px,color:#fff
    style ViewModels fill:#A0D995,stroke:#4CAF50,stroke-width:2px,color:#000

```

#### Rationale
- **Separation of Concerns:** MVVM cleanly separates UI rendering View, business logic ViewModel, and data Model, making the app easier to maintain and test.
- **Reactive Data Binding:** The ViewModel exposes observable state and allowing the UI to react to data changes automatically.
- **Reusability:** The ViewModel and Repository layers can be reused across different screens and reducing code duplication and centralizing data operations.
- **Scalability:** Changes in the data layer or business logic do not directly affect the View, ensuring a modular and scalable codebase.


### 5. Singleton Pattern

The Singleton Pattern is employed in our theme management system to guarantee that a single instance of our color configuration is used across the entire app. This design choice eliminates the risk of having inconsistencies and ensures that every UI component shares the same, unified color palette.

Kotlin centralizes all theme colors rather than declaring colors in each composable individually, all UI elements simply refer to this shared instance, promoting consistency and reducing redundancy.

```mermaid
classDiagram
    class AppColors {
        +primaryBlue: Color
        +lightGreyBackground: Color
        +transparentGrey: Color
    }

    class Theme {
        <<Folder>>
    }

    class Widgets {
        <<Folder>>
    }

    class Screens {
        <<Folder>>
    }

    class Services {
        <<Folder>>
    }

    Widgets --> AppColors : references
    Screens --> AppColors : references
    Services --> AppColors : references
    Theme --> AppColors

    style AppColors fill:#4FC3F7,stroke:#0277BD,stroke-width:2px,color:#FFFFFF
    style Theme fill:#BA68C8,stroke:#6A1B9A,stroke-width:2px,color:#FFFFFF
    style Widgets fill:#FFB74D,stroke:#F57C00,stroke-width:2px,color:#FFFFFF
    style Screens fill:#AED581,stroke:#558B2F,stroke-width:2px,color:#FFFFFF
    style Services fill:#4DB6AC,stroke:#00897B,stroke-width:2px,color:#FFFFFF

```

#### Rationale
- *Uniform Appearance:* Every component across the app draws from one shared theme configuration, ensuring a cohesive look.
- *Centralized Updates:* Changes to the color scheme are made in one place, streamlining maintenance and reducing repetitive modifications.
- *Optimized Resource Management:* By maintaining a single instance of the theme settings and the app conserves memory and enhances performance.
- *Modular Styling:* The singleton object encapsulates all styling details, making it easy to manage and update the UI design consistently.


### **Summary**
Singleton Instance

1.AppColors guarantees that only one instance of AppTheme is utilized.
   - Every call to AppColors.primaryColor() returns the same instance.

2.  Theme Accessibility
   - Widgets, Screens, and Services obtain their theme properties through AppTheme.
   - The Theme Folder centralizes all theme management logic.

3. Encapsulation of UI Styling
   - Essential elements like the primary color, background, highlights, and text colors are defined in a single location.

UI components work autonomously while still relying on a unified theme configuration, promoting flexibility, ease of maintenance and consistent UI appearance.


# 4. Implemented Features (IF)
List of all the features implemented in this sprint.
## Flutter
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



## Kotlin
### **1. Sensor Feature:** 

Users can refresh products with the tip which is about shaking their devices and the refresh feature completes.

https://github.com/user-attachments/assets/317e0615-7b70-4937-84a9-932117932627

### **2. Type 2 Related Feature:** 

Users can add products into their wishlist in Find and Offer feature where the app makes filters to each user's interests and ensure all the products are shown according to that criteria, improving general user experience even in the main menu.

<img width="496" alt="FEATURE B" src="https://github.com/user-attachments/assets/83afd27c-ae27-4b1c-b4ce-96b040cdbe5f" />

### **3. Context-Aware Feature:** 

The app keeps track of the time of the device where the app is located in order to make announcements and notifications based on the time so that the user is aware of the app.

<img width="496" alt="FEATURE C" src="https://github.com/user-attachments/assets/d7a41bef-a3c3-4b55-b008-ab079b1676a7" />

### **4. Smart Feature:** 

When the user enters a screen, they will see an important announcement regarding what has happened to their desired products. For example, this will notify the user that one of the items on their wish list has been offered to another user.



### **5. Authentication Feature:** 

- Registration Process

https://github.com/user-attachments/assets/d4e60dcd-f000-4300-9e0c-638a02ec78cd

- Login Process

https://github.com/user-attachments/assets/ecb4aaeb-ebe2-44e2-a566-fe0eda8d3ee4

### **6. External Servies Feature:** 


### **7. Onboarding Screen:** 

https://github.com/user-attachments/assets/e1a4e1a4-a204-48cd-b86c-d25cc78a8aef

This screen allows users to quickly search for products they want or list products they no longer need, offering greater exploration, accessibility, and options to UniMarket users.

https://github.com/user-attachments/assets/7dafbda1-6d07-44d0-bb1d-ce0ce7ee46de

# 5. Ethics Video

[![IMAGE ALT TEXT HERE](https://github.com/user-attachments/assets/8441fb0f-d474-4a3c-8cbd-3dc1223cce04)](https://drive.google.com/file/d/1b4jLwsA4d5VS7bSMIevV9aS4G_jLQGbs/view?usp=sharing)

https://drive.google.com/file/d/1b4jLwsA4d5VS7bSMIevV9aS4G_jLQGbs/view?usp=sharing


# 6. Extras

## Repository usage (GitFlow)

### 1. Considerations
This is the proposed structure that we followed, except for the first 3~ish commits on the repos (because these are not for integration, but for the creation of them and the file uploads). Below, we detail how branches will be organized, named, and the steps to follow to integrate changes while ensuring code quality before deployment.

---

### 2. Main Branch: `master`
The **master** branch is the **deployment branch**.
- **Purpose:** Only changes that are ready for production will be integrated.
- **Rule:** No developer will work directly on `master`; all changes must go through **Pull Requests (PRs)** from `develop`.

---

### 3. Feature Branches: `feature`
Feature branches are created for every **new feature or improvement**.
- **Naming Convention:**
```

feature/ (e.g., feature/create-user-model)

```
- **Purpose:** Allows each team member to develop and test changes in isolation before integrating them into `develop`.
- **Rules:** Each `feature` branch must:
- Start from `develop`.
- Contain **clear and descriptive commits**.
- Be merged back into `develop` via a **PR** after completion and review.

---

### 4. Workflow

#### 5.1 Creating a new branch


1. Create a new feature branch:
    
    ```sh
    git checkout -b feature/your-feature-name
    ```
    

#### 5.2 Making Changes

- Follow **atomic commits**: Keep changes small and modular with clear commit messages.
    
    ```sh
    git add .
    git commit -m "Brief and clear description of the change"
    ```
    

#### 5.3 Pushing changes to the remote repository

1. Push the feature branch:
    
    ```sh
    git push origin feature/your-feature-name
    ```
    
2. Open a **Pull Request (PR)**:
    - Open a **PR from `feature/your-feature-name` to `develop`**.
    - Provide a **clear description** of the change, including any relevant context.

#### 5.4 Code Review & Approval

- **Team Review:**
    - Other developers will review the PR, provide feedback, and ensure it meets the standards. (THIS IS SET IN THE RULES OF THE REPOSITORY)
- **Approval:**
    - Once approved, the feature can be merged into `develop`.

---

### 7. Additional Rules

- **No direct work on `master`.**
- **Descriptive branches:** Use names that clearly indicate the feature or change.
- **Clear commit messages:** Each commit should concisely describe its purpose.
- **Mandatory reviews:** All branches must be reviewed before being merged.

---

This is the GitFlow strategy that we used and it ensures an **organized, scalable, and efficient** workflow for our team.
