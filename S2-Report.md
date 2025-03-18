# **1. Business Questions (BQs)**  

This section outlines the key business questions (BQs) being addressed in this sprint, their classification, and the tools used to analyze them. These questions are essential for improving **performance, stability, and user engagement** within the UniMarket platform.  

---

## **BQ1: What is the average response time for search queries, and how does it fluctuate during peak usage hours?**  

### **Type:** 1
### **Tool:** Firebase Performance  

### **Rationale:**  
To ensure a **smooth and efficient search experience**, we will track the **average response time** of search queries across all sessions. By **monitoring fluctuations during peak hours**, we can identify **bottlenecks** that could degrade the user experience.  

**Implementation:**  
- We integrated **Firebase Performance Monitoring** to **track response times** for search queries.  
- Performance data will be segmented by **time of day** to analyze trends during high-traffic periods.  
- If significant slowdowns are detected, optimizations such as **caching, indexing, or backend scaling** will be prioritized.  

---

## **BQ2: What is the average crash rate per 1,000 sessions, and does it vary by device type or OS version?**  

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

## **BQ4: Which percentage of users interact with product-based recommendations and how does this impact their purchasing intentions?**

### **Type:** 4
### **Tool:** Firebase Analytics  

### **Rationale:**  
This question analyses how effectively are the product-based recommendations an its influence on purchasing decisions. By measuring the interaction rate with these recommendations, the business team can determine if the recommendations should be optimised with recommendation algorithms to boost revenue.
  

**Implementation:**  
- **Firebase Analytics** will track user interactions with recommendation components across the app..  
- **The data will be segmented** by user demographics, device type, and time to uncover patterns in engagement. 
- The analysis will be used on recommendation features and inform specific marketing strategies, ensuring that the recommendations **contribute to increased sales and improved user satisfaction**.  

# 2. Analytics Pipeline (AP)
- **Description:** Overview of the analytics pipeline designed for the app.
- **Diagram:** Provide a visual representation of the pipeline.
- **Rationale:** Justification of the design choices.

# 3. Architectural Design (AD)

## Database

This Firestore database schema is structured to efficiently manage a marketplace application, allowing users to sell, buy, and interact with products. Below is a detailed breakdown of each collection and subcollection, along with the reasoning behind the design choices.

```mermaid
graph TD
  %% Colecci€n USERS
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

  %% Subcolecci€n WISHLIST (dentro de USERS)
  subgraph wishlist Subcollection
    UW[productID: string; addedAt: timestamp]
  end

  %% Subcolecci€n REVIEWS (dentro de USERS para vendedores)
  subgraph reviews Subcollection
    UR[reviewerID: string; 
    rating: number; 
    comment: string; 
    createdAt: timestamp]
  end

  %% Colecci€n PRODUCTS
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

  %% Colecci€n ORDERS
  subgraph orders Collection
    O[orderID: string; 
    productID: string; 
    buyerID: string; 
    sellerID: string; 
    price: number; 
    orderDate: timestamp; 
    status: string]
  end

  %% Colecci€n CLASSES (filtro por clase)
  subgraph classes Collection
    C[classId: string; 
    className: string; 
    majorId: string; 
    createdAt: timestamp]
  end

  %% Colecci€n MAJORS (cada clase tiene un major)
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

  %% Comentarios (no aparecen en el diagrama, pero se explican a continuaci€n)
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
  - Retrieving all **products for a user**.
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


# 4. Implemented Features (IF)
List of all the features implemented in this sprint.

## Flutter
### **1. Sensor: QR Camera**  
The application integrates a **QR code scanner** using the device’s camera. This feature enables quick access to product details, allowing users to scan QR codes instead of manually searching for items.  

### **2. Type 2 Question related Feature: Product Preferences and Filters**  
Users can refine their browsing experience with **custom recommendations** based on their interests. These filters applied automatically to their home screen ensure that products shown are tailored to individual preferences, improving usability and engagement. 

### **3. Context-Aware Feature: Bluetooth Proximity**  
The app leverages **Bluetooth connectivity** to detect nearby users or available offers within a specific range. This enhances location-based interactions, enabling real-time recommendations and localized product discovery.  

### **4. Smart Feature: Wishlist Activity Notifications**  
Users receive **notifications** when items in their wishlist are trending or being frequently viewed. This helps them stay informed about demand changes, ensuring they don’t miss out on popular products.  

### **5. Authentication**  
A secure authentication system is already implemented, allowing users to **sign in, register, and manage their accounts** within the platform.  

### **6. External Services: In-App Messaging**  
The app integrates **Firebase In-App Messaging**, enabling seamless real-time communication between users. This feature supports transactional messages, promotional updates, and personalized interactions.  

### **7. Mini Feature: Fake Payment System**  
A simulated **payment system** allows users to complete transactions within the app **without real monetary transactions**. This is useful for testing, UI demonstration, and non-monetary exchanges.

### **8. Onboarding Screen**  
The **onboarding screen** introduces new users to the core functionalities of UniMarket. It provides an overview of how to **search, offer, and purchase** items, ensuring a smooth first-time experience.  

## **9. Extra: Splash Screen**  
A **splash screen** enhances the app’s branding while **loading essential resources** before the main interface appears. It ensures a polished and professional user experience.  

## **10. Find and Offer Screen**  
This screen allows users to either **search for products** (Find) or **list items for sale or exchange** (Offer). It serves as the core interface for browsing and offering items within UniMarket.  

## **11. Order Tracking Screen**  
Users can **track the status of their orders** in real-time, ensuring they stay informed about purchases and deliveries.  

# 5. Ethics Video
Of ethical considerations.

# 6. Extras

## Repository usage (GitFlow)

### 1. Considerations
This is the proposed structure that we followed, except for the first 3~ish commits on the repos (because these are not for integration, but for the creation of them and the file uploads. Below, we detail how branches will be organized, named, and the steps to follow to integrate changes while ensuring code quality before deployment.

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
