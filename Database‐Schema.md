
# D. Database Schema

## 1. Purpose

This section describes the Firestore database structure used by Athlete Hub. Cloud Firestore is used to store user information, athlete profiles, chat rooms, messages, connections, and sports-related game information.

The database is organized into collections and documents. Some collections also contain subcollections to support related data.

## 2. Database Collections

The main Firestore collections currently identified in Athlete Hub are:

- `AthleteHubFirestore`
- `chat_rooms`
- `chats`
- `connections`
- `games`

The `chat_rooms` collection contains a `messages` subcollection for individual chat messages.

## 3. Collections and Documents

### 3.1 AthleteHubFirestore

Stores user and athlete profile information.

| Field | Data Type | Description |
|---|---|---|
| created_time | Timestamp | Account or profile creation time |
| display_name | String | User's display name |
| email | String | User's email address |
| skill | String | Athlete's skill level |
| uid | String | Firebase user ID |

### 3.2 chat_rooms

Stores information about chat rooms and their participants.

| Field | Data Type | Description |
|---|---|---|
| created_at | Timestamp | Chat room creation time |
| created_by | String | ID of the user who created the room |
| is_active | Boolean | Indicates whether the room is active |
| last_message | String | Most recent message |
| last_message_at | Timestamp | Time of the most recent message |
| participant_ids | Array of String | IDs of users participating in the room |
| room_name | String | Name of the chat room |

#### Subcollection: messages

Stores individual messages belonging to a chat room.

| Field | Data Type | Description |
|---|---|---|
| message / messages | String | Message content |
| room_id | String | ID of the associated chat room |
| sender_id | String | ID of the message sender |
| timestamp | Timestamp | Time the message was sent |

**Note:** The inspected documents use both `message` and `messages` for the message content field.

### 3.3 chats

Stores chat conversation information and references to participating users.

| Field | Data Type | Description |
|---|---|---|
| lastMessage | String | Most recent message content |
| timeStamp | Timestamp | Time of the most recent message |
| userNames | Array of String | Names of participating users |
| users | Array of Document Reference | References to user documents |

### 3.4 connections

Stores connection requests and connection relationships between users.

| Field | Data Type | Description |
|---|---|---|
| accepted_time | Timestamp | Time the connection was accepted |
| created_time | Timestamp | Time the connection was created |
| receiver_ref | Document Reference | Reference to the receiving user |
| sender_ref | Document Reference | Reference to the sending user |
| status | String | Current connection status |

### 3.5 games

Stores sports-related game and event information.

| Field | Data Type | Description |
|---|---|---|
| attendees | Array of Document Reference | References to participating users |
| creator | Document Reference | Reference to the event creator |
| date | String | Event date |
| description | String | Event description |
| game_title | String | Event title |
| location | String | Event location |
| public | Boolean | Indicates whether the event is public |
| skill | String | Required or intended skill level |
| sport | String | Sport associated with the event |
| time | String | Event time |
| totalPlayers | Integer | Total number of players |

## 4. Database Relationships

The database uses document references and user IDs to connect related records.

- The `connections` collection links users through `sender_ref` and `receiver_ref`.
- The `chats` collection stores references to participating user documents.
- The `games` collection connects event creators and attendees to user documents.
- The `chat_rooms` collection identifies participants using `participant_ids`.
- The `messages` subcollection stores messages associated with individual chat rooms through `room_id`.

## 5. Data Types

The database uses the following Firestore data types:

- **String:** Text values such as names, emails, descriptions, and status.
- **Timestamp:** Date and time values.
- **Boolean:** True or false values.
- **Integer:** Whole-number values such as total player counts.
- **Array:** Lists of values or document references.
- **Document Reference:** References to other Firestore documents.

## 6. JSON Schema

The Firestore database uses structured documents with fields and data types. The collection descriptions and field tables above document the observed database structure.

The schema reflects the inspected Firestore documents and may be extended as additional application features are developed.
