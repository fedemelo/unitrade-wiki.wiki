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
  - [4. List of implemented features](#4-list-of-implemented-features)

## 1. Business Questions

The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. Notice the questions are a subset of [those presented in the Sprint 1 Deliverable](./Sprint1#6-business-questions).

| № | Business question | Type | Rationale | View in which it was implemented |
| - | --- | --- | --- | --- |
| 1 | TODO | TODO | TODO | TODO |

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

TODO: Diagram and explanation/rationale

### 3.2 High-Level Architecture Diagram

![ArchitectureDiagram drawio](https://github.com/user-attachments/assets/66c60467-378b-41a6-bc20-82727893d9f7)

The previous diagram represents a high-level architecture diagram that will be implemented for this sprint in both applications in they use the MVVM (Model-View-ViewModel) architecture pattern. The components are divided into 3 main sections: View, ViewModel and Model. The view section is the user interface where the user interacts with the app. It captures UI events (e.g., button clicks, data inputs) from the user and sends these to the ViewModel. It also listens for Property change events that come from the ViewModel to update the UI. The next layer, the ViewModel, acts as an intermediary between the view and the model, it processes the UI events from the and interacts with the model. When the information from the model changes, it sends an event to the view to update the UI accordingly. Finally, the model layer represents the business and logic of the application and notifies the ViewModel of changes. This layer is also the one responsible for interacting with the FireBase service. For this sprint we have implemented 3 Firebase services which are: Authenticacion, Storage and Realtime Database. Authenticacion simply allows the app to register and sign In users using email and password. Storage will handle images corresponding to products that the users can upload. And realtime database will store structured data corresponding to user information such as name, favorite categories and what products they have bought, sold and published.

### 3.3 UML Component Diagram

TODO: Diagram and explanation/rationale

### 3.4 UML Class Diagrams (Swift)

#### 3.4.1 Class Diagram: Strategy Pattern

![StrategyClassDiagram](https://github.com/user-attachments/assets/de04ddee-e44b-45c6-98e3-b099a6ade6b9)

The class diagram above shows the implementation of the Strategy design pattern in the Swift application. The Strategy pattern allows a class, typically called the *context*, to choose its behavior at runtime, by selecting an *strategy*. In this case, the `UploadProductForm` class is the context, and it can choose between two strategies: `SaleProductStrategy` and `RentProductStrategy`. The `ProductUploadStrategy` protocol defines the interface for the strategies, which are then implemented by the concrete classes. The context class has a property of type `ProductUploadStrategy`, which is set at runtime to either of the concrete strategies. This way, the context class can delegate the behavior to the strategy class, which can be changed without modifying the context class.

### 3.5 Widget/Component Diagrams (Flutter)

TODO: Diagram and explanation/rationale

## 4. List of implemented features

The following table contains all the features that were implemented in this sprint with its characteristics.

| № | Feature | Description | Characteristics |
| - | --- | --- | --- |
| 1 | Login/Registration and Interests View | This feature allows users to register and log in, while also asking them for their interests (e.g., study major or hobbies), similar to Pinterest's onboarding. This data helps categorize users and personalize their experience. | 1. User authentication<br/> 2. Aids the smart feature functionality (interest-based personalization) |
| 2 | Available Products View (Buy/Rent) | A homepage that displays available products to buy or rent. It includes filters, categories, and personalized recommendations based on the user's interests. | 1. Smart feature (personalized suggestions based on user tags)<br/>2. External service integration (Firebase) |
| 3 | Product Upload View | A form where users can upload a product for sale or rent, including details such as name, description, price, and type (rent/sale). Users can also upload or take a picture of the product. | 1. Uses phone sensors (camera for photos) |
| 4 | Context-aware light or dark mode | The app automatically switches between light and dark mode based on the time of day. | 1. Context-aware feature (time of day) |