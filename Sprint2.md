# Sprint 2: Deliverable

This page gathers all deliverables expected for Sprint 2.

- [Sprint 2: Deliverable](#sprint-2-deliverable)
  - [1. Business Questions](#1-business-questions)
  - [2. Analytics Pipeline](#2-analytics-pipeline)
  - [3. Architectural Design](#3-architectural-design)
    - [3.1 Technology Stack Overview](#31-technology-stack-overview)
    - [3.2 High-Level Architecture Diagram](#32-high-level-architecture-diagram)
    - [3.3 UML Component Diagram](#33-uml-component-diagram)
    - [3.4 UML Class Diagrams (Swift)](#34-uml-class-diagrams-swift)
      - [3.4.1 Class Diagram: Strategy Pattern](#341-class-diagram-strategy-pattern)
    - [3.5 Widget/Component Diagrams (Flutter)](#35-widgetcomponent-diagrams-flutter)
      - [3.5.1 Class Diagram: Singleton pattern](#351-class-diagram-singleton-pattern)
  - [4. List of implemented features](#4-list-of-implemented-features)

## 1. Business Questions

The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. Notice the questions are a subset of [those presented in the Sprint 1 Deliverable](./Sprint1#6-business-questions).

| №  | Business question                                                                                              | Type  | Rationale                                                                                                      | View in which it was implemented  |
| -- | -------------------------------------------------------------------------------------------------------------- | ----- | -------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| 1  | What is the distribution of app crashes by device type and operating system version?                            | Type 1 | Helps understand which devices and OS versions are more prone to crashes, guiding testing and optimization.     | Analytics pipeline (Dashboard)    |
| 2  | How many items listed by the user have received offers in the past week?                                        | Type 2 | Keeps users engaged by notifying them about interest in their listed items.                                     | Seller Dashboard                  |
| 3  | *Which materials or items frequently searched by the user are currently available for purchase or trade?         | Type 2 | Provides real-time updates on available items that match the user’s search history, improving content relevancy. | Categories Page                   |
| 4  | How many transactions has the user successfully completed in the past month?                                    | Type 2 | Builds trust and reputation by showing a user’s activity and reliability.                                       | Buyer/Renter History               |
| 5  | How many times has the user’s listing been viewed or saved by other users?                                      | Type 2 | Visibility metrics motivate users to optimize their listings or engage more with the app.                       | Product Detail View               |
| 9  | Which days and times see the highest user engagement on the app?                                                | Type 4 | Identifying peak usage times helps negotiate better ad placements and rates with third-party advertisers.        | Analytics pipeline (Dashboard)    |
| 10 | What are the most popular categories of materials listed and traded on the app?                                 | Type * (2, 3, 4) | Optimizes features for popular categories internally and provides data to external partners.                    | Categories Page                   |
| 11 | *How does the proportion of renting vs purchasing materials vary among students depending on major and semester? | Type * (2, 3, 4) | Improves app experience by understanding user behavior; can lead to new features and external data insights.     | Analytics pipeline (Dashboard)    |


## 2. Analytics Pipeline

TODO: Describe  and  deliver  a  diagram  of  your design of your analytics stack/pipeline

## 3. Architectural Design

A complete architectural design of the system is provided in the form of numerous diagrams, most of them adhering to the UML standard. The diagramas comprehensively display the architectural styles, patterns and tactics that were used, as well as the design patterns leveraged. Each diagram has an explanation that details the rationale behind the design choices.

The chosen diagrams are:
- Technology Stack Overview
- High-Level Architecture Diagram
- UML Component Diagram
- UML Class Diagrams (Swift)
- Widget/Component Diagrams (Flutter)

### 3.1 Technology Stack Overview

![Technological-Stack](https://github.com/user-attachments/assets/d864494f-5737-4630-8d45-03a599cc5d8e)

The mobile app project leverages a diverse set of technologies to ensure a high-performance, cross-platform experience, supported by robust backend services and third-party integrations.

1. **Frontend**: 
   - **Flutter (Android-specific)**: Flutter is used for developing the Android version of the app, leveraging its widget-based architecture to create a reactive and dynamic UI. The language used in Flutter is Dart, which allows for cross-platform development and future expansion or modification.
   - **Swift (iOS-specific)**: For the iOS version, Swift is utilized to provide native performance and platform-specific features, ensuring the app delivers an optimal experience for iOS users. The language used for iOS development is Swift.

2. **Backend Services**:
   - **Firebase**: Core services from Firebase power key app functionalities, including:
     - **Firebase Authentication**: Provides secure user authentication, allowing users to register and log in via email and password.
     - **Firebase Storage**: Handles the storage of images and other files uploaded by users for product listings.
     - **Firebase Realtime Database**: Supports real-time data syncing, storing user data, product details, and interactions, enabling dynamic updates without delays.
   - **RESTful API (FastAPI)**: In addition to Firebase, a custom backend is implemented using **FastAPI**, a modern and highly efficient Python web framework. This RESTful API provides additional functionality, such as determining product categories when users upload items. FastAPI ensures fast, scalable services that handle tasks complementary to Firebase, improving the app’s overall flexibility and performance.

3. **Analytics**:
   - **Custom Analytics Pipeline**: The analytics pipeline tracks key user metrics, crashes, and engagement data, providing valuable insights that help answer business questions. These insights drive data-informed improvements, feature optimizations, and enhance decision-making processes for future development.



### 3.2 High-Level Architecture Diagram

![ArchitectureDiagram drawio](https://github.com/user-attachments/assets/66c60467-378b-41a6-bc20-82727893d9f7)

The previous diagram represents a high-level architecture diagram that will be implemented for this sprint in both applications in they use the MVVM (Model-View-ViewModel) architecture pattern. The components are divided into 3 main sections: View, ViewModel and Model. The view section is the user interface where the user interacts with the app. It captures UI events (e.g., button clicks, data inputs) from the user and sends these to the ViewModel. It also listens for Property change events that come from the ViewModel to update the UI. The next layer, the ViewModel, acts as an intermediary between the view and the model, it processes the UI events from the and interacts with the model. When the information from the model changes, it sends an event to the view to update the UI accordingly. Finally, the model layer represents the business and logic of the application and notifies the ViewModel of changes. This layer is also the one responsible for interacting with the FireBase service. For this sprint we have implemented 3 Firebase services which are: Authenticacion, Storage and Realtime Database. Authenticacion simply allows the app to register and sign In users using email and password. Storage will handle images corresponding to products that the users can upload. And realtime database will store structured data corresponding to user information such as name, favorite categories and what products they have bought, sold and published.

### 3.3 UML Component Diagram

TODO: Diagram and explanation/rationale


### 3.4 UML Class Diagrams (Swift)

#### 3.4.1 Class Diagram: Strategy Pattern

![StrategyClassDiagram](https://github.com/user-attachments/assets/8e200c15-969e-4b76-a34a-5ec52adb5c77)

The class diagram above shows the relationship between the classes that implement the Product Upload feature. Given that the views designed for uploading a product for sale and those for uploading a product for rent share many similarities, writing a separate view for each would result in unnecessary code duplication. Therefore, the Strategy pattern was considered appropriate.

The class diagram above shows the implementation of the Strategy design pattern. The Strategy pattern allows a class, typically called the *context*, to choose its behavior at runtime by selecting a *strategy*. In this case, the `UploadProductViewModel` class (which manages the `UploadProductView` class) is the context, and it can choose between two strategies: `SaleProductStrategy` and `RentProductStrategy`. The `ProductUploadStrategy` protocol defines the interface for the strategies, which are implemented by the concrete classes. The context class has a property of type `ProductUploadStrategy`, which is set at runtime to one of the concrete strategies. This is determined by the view where the user decides whether to sell or rent a product, which is `ChooseUploadTypeView`.

In this way, the context class can modify its behavior, and this change is delegated to the strategy class. The strategy can be changed without modifying the context class. Using this pattern provides two main benefits:

- If we ever want to add another option that is neither renting nor selling (e.g., donating to the university, or some other option), adding the new strategy will be straightforward. It is very clear how to add it and the code is completely independent of the other strategies.
- If we ever want to change the way putting a product for sale or rent works, such as adding or removing fields, it is clear where the changes should be made, and they will not affect any other code (neither the main context class nor the other strategies).

#### 3.4.2. Class Diagram: Singleton pattern

![image](https://github.com/user-attachments/assets/cc5b1402-2489-4a06-bf70-7f89d4cdc6bb)

The previous diagram represents the singleton pattern implemented for the FirebaseAuth instance. This pattern offers several advantages, particularly allowing consistent access to the same instance throughout all the application. By allowing only a single instance of a class to be created, the singleton pattern prevents the unnecessary overhead of creating multiple instances that could lead to resource exhaustion or data inconsistency. For example, in the case of FirebaseAuthManager, the singleton pattern ensures that all parts of the application reference the same instance of the FirebaseAuth service, thereby centralizing authentication logic and promoting efficient resource management. This leads to a more streamlined architecture, where changes or updates to authentication logic only need to occur in one place, simplifying maintenance and reducing the potential for errors.

Moreover, the singleton pattern enhances the ease of access to critical functionalities across different components of an application. In the context of the UniTrade application, having a single instance of FirebaseAuthManager allows any part of the app, including the login view and view model, to easily access authentication methods without the need to instantiate multiple objects. This centralized access not only promotes code reuse and consistency but also encourages best practices in software design. By managing global state effectively and reducing the complexity of dependency management, the singleton pattern contributes to cleaner, more maintainable code, which is essential for long-term project success.

### 3.5 Widget/Component Diagrams (Flutter)

#### 3.5.1 Class Diagram: Strategy Pattern

![Strategy Pattern Flutter](https://github.com/user-attachments/assets/c08b9c98-92c3-4283-9017-099a3417d666)

The class diagram shows how the Strategy pattern is used in the Flutter app's product upload feature to improve code reuse and flexibility. The main components are:

1. **UploadProductView**
   - Inherits from `StatelessWidget`, indicating that it is a Flutter UI component.
   - Contains a `_type` attribute that determines the product type.

2. **UploadProductViewModel (Context)**
   - Acts as the context in the Strategy pattern.
   - Contains a `_strategy` attribute of type `UploadProductStrategy`.
   - Maintains various form-related attributes such as `_name`, `_description`, `_price`, etc.
   - The `submit` method implements the logic to manage product data using the strategy.

3. **UploadProductStrategy (Interface)**
   - Defines an interface for product strategies with methods `saveImage`, `saveProduct`, and `toMap`.

4. **Concrete Strategies (SaleStrategy and LeaseStrategy)**
   - Implements the `UploadProductStrategy`.
   - Each strategy class contains its own attributes, like `userId`, `type`, `name`, `description`, and specific attributes for its purpose (e.g., `rentalPeriod` for `LeaseStrategy`).
   - Provides specific implementations for the strategy methods.

The Strategy pattern reduces code duplication by allowing `UploadProductViewModel` to delegate the behavior to different strategy classes based on product type (sale or lease). The context can select an appropriate strategy at runtime, enabling dynamic behavior changes without altering the context class itself. Similar to the iOS Swift case, adding new strategies (e.g., donation, exchange) is straightforward. Each new strategy can be implemented as a new class conforming to `UploadProductStrategy`, without modifying existing code. Likewise, if the logic for handling product uploads needs alteration (such as adding fields), changes are confined to the specific strategy class, preventing unintended effects in other parts of the application.


#### 3.5.2 Class Diagram: Singleton pattern

![Singleton drawio (4)](https://github.com/user-attachments/assets/0f990154-174b-4b9a-b343-08616c0b0544)

The class diagram above shows the implementation done in the code of the Singleton pattern in the Flutter application. In this case the Singleton pattern is used to ensure that a class has only one instance while providing a global access point to that instance. This is particularly useful in our application for the different FireBase services which needs to coordinate actions across all the application. Whereas before each component of the application had to create its own FireAuth instance (same for firestore and firebaseStorage), now there is a single instance which all of the files call in order to use the functionalities.

By ensuring a single instance of Firebase services is shared across the entire application, it provides a clean, efficient, and maintainable way to handle Firebase operations. This allows the app to avoid redundancy, maintain consistent states, and ensure proper resource management.




## 4. List of implemented features

| №  | Feature                          | View                      | Description                                                                                           | Characteristics                                                    |
| -- | -------------------------------- | ------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 1  | User Authentication              | Login and Create Account   | Allows users to register and log in.                                                                  | 1. User authentication                                              |
| 2  | Interest-based Personalization    | Recommendations   | Collects user interests (e.g., study major or hobbies) during onboarding to personalize the experience. | 1. Aids the smart feature functionality (interest-based personalization) |
| 3  | Product Listings                 | Home Page                 | Displays products available to buy or rent on the homepage with filters and categories.                | 1. External service integration (Firebase)                          |
| 4  | Personalized Recommendations      | Home Page            | Recommends products based on the user's interests or preferences.                                      | 1. Smart feature (personalized suggestions based on user tags)      |
| 5  | Product Upload                   | Product Upload             | Allows users to upload products for sale or rent, with fields for name, description, price, and type.   | 1. Uses phone sensors (camera for photos)                           |
| 6  | Light/Dark Mode                  | N/A                        | Automatically switches between light and dark mode based on the time of day.                           | 1. Context-aware feature (time of day)                              |

