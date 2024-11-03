# Sprint 3: Deliverable

This page gathers all deliverables expected for Sprint 3.

It also includes explanations on many aspects that are expected to be explained during the Viva Voce; they are included here to potentially serve as an aid during the presentation.

The numbering of the sections in this document follows the numbering of the sections in the deliverable. However, the order of the sections differs.

- [Sprint 3: Deliverable](#sprint-3-deliverable)
  - [9.a. Delivered Features](#9a-delivered-features)
    - [1. Features implemented in Sprint 2](#1-features-implemented-in-sprint-2)
    - [3 \& 9b. Business Questions](#3--9b-business-questions)
  - [2, 6 \& 9c. Eventual Connectivity](#2-6--9c-eventual-connectivity)
    - [Eventual Connectivity Scenarios](#eventual-connectivity-scenarios)
    - [Eventual Connectivity Diagrams](#eventual-connectivity-diagrams)
  - [4 \& 9e. Concurrency or Multi-threading](#4--9e-concurrency-or-multi-threading)
    - [Swift](#swift)
    - [Flutter](#flutter)
  - [5 \& 9d. Local Storage](#5--9d-local-storage)
    - [Swift](#swift-1)
    - [Flutter](#flutter-1)
  - [7 \& 9f. Caching](#7--9f-caching)
    - [Swift](#swift-2)
    - [Flutter](#flutter-2)

## 9.a. Delivered Features

This section lists all the features that are delivered in this third sprint. The features are comprised of those implemented for the second sprint and those implemented for the current sprint. A subsection is devoted to each.

### 1. Features implemented in Sprint 2

All [features that were proposed for Sprint 2](./Sprint2#1-business-questions) were implemented correctly and in a timely manner, so no changes were necessary.

### 3 & 9b. Business Questions

The following table contains all the business questions that were implemented in this sprint, with their respective type, rationale, and the view in which they were implemented. Notice the questions are a subset of [those presented in the Sprint 1 Deliverable](./Sprint1#6-business-questions) and they differ from [those used in the Sprint 2 Deliverable](./Sprint2#1-business-questions).

| №   | Business question | Type | Rationale | View in which it was implemented |
| --- | ----------------- | ---- | --------- | -------------------------------- |
| 1   | TODO              | TODO | TODO      | TODO                             |
| 2   | TODO              | TODO | TODO      | TODO                             |
| 3   | TODO              | TODO | TODO      | TODO                             |
| 4   | TODO              | TODO | TODO      | TODO                             |
| 5   | TODO              | TODO | TODO      | TODO                             |
| 6   | TODO              | TODO | TODO      | TODO                             |

## 2, 6 & 9c. Eventual Connectivity

### Eventual Connectivity Scenarios

| ID | Title | Event Description | System Response | Possible Antipatterns | Caching and Retrieving Strategy | Storage Type | Stored Data Type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | No connectivity on login | The user is trying to log in with Microsoft in the app but has no internet connection (Wi-Fi or mobile) | Network only: The system does not allow login and informs the user to try again when a connection is available. | Anti-pattern #6 & #10: Redirection without connectivity check | Doesn't apply | Doesn't apply | Doesn't apply |
| 2 | No connectivity when selecting semester, categories, and major | The user tries to upload their information but has no connectivity to upload the data. | Network falling back to cache: The app checks if there is a connection; if there is, it uploads the information. If not, it stores the data in local storage and uploads it when connectivity is restored. In the meantime, the user can navigate to the home page. | Anti-pattern #2: Stuck progress notification. The app should not be stuck because the data can't be uploaded; instead, it should queue it and allow user navigation. | Doesn't apply | NoSQL database (for Flutter, we use Hive) | We created a class, `FirebaseQueuedRequest`, which has the collection path, document ID, data, and operation. |


### Eventual Connectivity Diagrams

The eventual connectivity diagrams show how the application behaves on the eventual connectivity scenarios.



## 4 & 9e. Concurrency or Multi-threading

### Swift



### Flutter




## 5 & 9d. Local Storage

### Swift



### Flutter

For the Flutter application, the main strategy we implemented for local storage is the use of the `shared_preferences` library to save essential user information. Specifically, when the user first logs into the application, we use local storage to save the user's major, categories, and semester, which can later be accessed even when the application is offline. Another instance where we save user preferences is in the user profile view, where the user has the option to select either light or dark mode or use a time-aware theme. This preference is saved in local storage, ensuring that the app theme does not rely on internet connectivity.

The second use of local storage is a NoSQL database utilizing the `Hive` library, allowing the app to create an instance of a NoSQL database used by various app components to queue API requests. This way, requests that the app cannot make while offline are stored so that, once the app is back online, it can send all the requests to Firebase, ensuring no user information is lost.


## 7 & 9f. Caching

### Swift



### Flutter


