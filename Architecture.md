# B. Architecture

## 1. Architecture Diagram

Athlete Hub follows a client-server architecture. The mobile application is developed using FlutterFlow, while Firebase provides the backend services for authentication, data storage, analytics, and application configuration.

The frontend communicates with Firebase services to manage user accounts, retrieve and update athlete information, and support application features.

## 2. Frontend Architecture

The frontend is built using FlutterFlow and Flutter. It provides the user interface and handles user interactions, navigation, and presentation of application data.

The main frontend components include:

- **Authentication Pages:** Account creation and login screens.
- **Home Page:** The main landing page after login.
- **Athlete Profile:** Displays athlete information and profile details.
- **Network Page:** Allows users to browse other athletes.
- **Events:** Displays sports-related event information.
- **Statistics:** Presents athlete performance information.
- **Settings:** Provides account and application preferences.

FlutterFlow Actions are used to implement navigation and connect UI components with backend services.

## 3. Backend Architecture

Firebase provides the backend infrastructure for Athlete Hub.

The main backend services include:

- **Firebase Authentication:** Handles user registration and login.
- **Cloud Firestore:** Stores user accounts, athlete profiles, and other application data.
- **Firebase Analytics:** Collects application usage events and metrics.
- **Firebase Remote Config:** Controls configurable application features and supports A/B testing.

The frontend interacts with these services to provide application functionality and manage user data.