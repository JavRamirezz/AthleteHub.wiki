
# G. Backend Services

## 1. Purpose

This section describes the backend services integrated into Athlete Hub. Firebase provides the main backend infrastructure for user authentication, data storage, analytics, and application configuration.

## 2. Authentication

Athlete Hub uses Firebase Authentication to manage user accounts and authentication.

The application supports email and password authentication.

Main authentication functions include:

- User account registration.
- User login with existing credentials.
- Authentication state management.
- User logout.

Firebase Authentication verifies user credentials and manages authenticated sessions.

## 3. Cloud Functions

Cloud Functions provide server-side functionality for applications that require backend processing.

Athlete Hub primarily uses FlutterFlow and Firebase integrations for its backend operations.

Any custom Cloud Functions deployed for the project should be documented here, including:

- Function name.
- Trigger type.
- Purpose and functionality.
- Input parameters and output.
- Deployment configuration.

## 4. Database Services

Athlete Hub uses Cloud Firestore as its primary database.

Firestore stores:

- User and athlete profile information.
- Chat room information.
- Chat messages.
- User connections.
- Sports-related games and events.

The database is organized into collections and documents. The `messages` subcollection is used to store individual messages associated with chat rooms.

## 5. Database Security

Firestore Security Rules control access to stored application data.

These rules define which users can read, create, update, or delete documents.

Authentication information can be used in security rules to restrict access to authorized users and protect user-related data.

The database security configuration should be reviewed to ensure that users can only access data permitted by the application's access policies.

## 6. Metrics and Analytics

Firebase Analytics is used to collect application usage events and help evaluate user engagement.

The project tracks interactions related to:

- Profile views.
- Statistics views.
- Contact button clicks.
- Contact-related actions.

These events provide information about how users interact with the application's main features.

## 7. A/B Testing

Athlete Hub uses Firebase A/B Testing and Remote Config to evaluate alternative feature configurations.

The project includes the following experiments:

### 7.1 Athlete Statistics Display

This experiment compares two ways of presenting athlete statistics:

- Card-based layout.
- List-based layout.

The goal is to evaluate which presentation provides a better user experience.

### 7.2 Contact Button Display

This experiment evaluates whether displaying a Contact button encourages users to interact with other athletes.

Relevant metrics include:

- `contact_button_click`
- `contact_action`

## 8. Remote Configuration

Firebase Remote Config allows the application to retrieve configuration values without requiring a new app release for every supported configuration change.

Athlete Hub uses Remote Config to support configurable feature behavior and A/B testing.

The configuration can be used to control interface variations and evaluate different application experiences.

## 9. Other Services

The application also uses Firebase services and FlutterFlow integrations to support its mobile functionality.

The main backend infrastructure consists of:

- Firebase Authentication.
- Cloud Firestore.
- Firebase Analytics.
- Firebase Remote Config.

These services work together to support the application's authentication, data management, analytics, and feature configuration.
