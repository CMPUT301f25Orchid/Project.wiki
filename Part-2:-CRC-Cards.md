## **Auth & Device Management**

### **AuthManager (Controller)**

| **Responsibilities**                                                             | **Collaborators**                               |
| -------------------------------------------------------------------------------- | ----------------------------------------------- |
| Generate or retrieve the current device’s unique ID via `DevicePrefsManager`.    | `DevicePrefsManager`                            |
| Ensure a user record exists in Firestore (`UserDB`, `EntrantDB`, `OrganizerDB`). | `UserDB`, `EntrantDB`, `OrganizerDB`, `AdminDB` |
| Determine active role (entrant / organizer / admin).                             | `EntrantDB`, `OrganizerDB`                      |
| Promote a user to organizer role when creating an event.                         | `OrganizerDB`                                   |

---

### **DevicePrefsManager (Utility)**

| **Responsibilities**                                            | **Collaborators**                |
| --------------------------------------------------------------- | -------------------------------- |
| Generate a persistent UUID and store it in `SharedPreferences`. | `AuthManager`                    |
| Return cached deviceId on future app launches.                  | All controllers needing identity |

---

---

## **User & Roles**

### **User (Model)**

| **Responsibilities**                                             | **Collaborators**                     |
| ---------------------------------------------------------------- | ------------------------------------- |
| Store shared user info (name, email, phone, fcmToken, deviceId). | `UserDB`, `AuthManager`               |
| Link to specific role documents (Entrant / Organizer / Admin).   | `EntrantDB`, `OrganizerDB`, `AdminDB` |

---

### **Entrant (Model)**

| **Responsibilities**                                         | **Collaborators**                             |
| ------------------------------------------------------------ | --------------------------------------------- |
| Represent a participant using deviceId.                      | `EntrantDB`, `User`                           |
| Maintain participation history and notification preferences. | `LotteryController`, `NotificationController` |

---

### **Organizer (Model)**

| **Responsibilities**                   | **Collaborators**            |
| -------------------------------------- | ---------------------------- |
| Represent organizer role via deviceId. | `OrganizerDB`, `AuthManager` |
| Track list of created events.          | `EventDB`, `EventController` |

---

### **Admin (Model)**

| **Responsibilities**                                         | **Collaborators**            |
| ------------------------------------------------------------ | ---------------------------- |
| Represent system admin (basic moderation features optional). | `AdminDB`                    |
| Manage removal of users/events (future feature).             | `AdminController` *(future)* |

---

---

## **Event Module**

### **Event (Model)**

| **Responsibilities**                                                                       | **Collaborators**                      |
| ------------------------------------------------------------------------------------------ | -------------------------------------- |
| Store event info (`title`, `desc`, `capacity`, `dates`, `price`, `posterPath`, `qrSlug`).  | `EventDB`, `Organizer`                 |
| Maintain participant lists: `waitingList`, `invitedList`, `enrolledList`, `cancelledList`. | `EventController`, `LotteryController` |
| Control registration state (open / closed / full).                                         | `EventController`                      |

---

### **EventActivity / EventDetailActivity (View)**

| **Responsibilities**                      | **Collaborators**    |
| ----------------------------------------- | -------------------- |
| Display event details and poster image.   | `EventController`    |
| Allow entrants to join or leave waitlist. | `WaitlistController` |
| Show registration countdown.              | `EventController`    |

---

### **EventController (Controller)**

| **Responsibilities**                           | **Collaborators**                         |
| ---------------------------------------------- | ----------------------------------------- |
| Create, update, and publish events.            | `Organizer`, `EventDB`                    |
| Generate and attach QR slug.                   | `QRService`                               |
| Handle poster upload.                          | `StorageConnector`                        |
| Provide event lists (public or by organizer).  | `EventDB`, `OrganizerController`          |
| Update counters after join/leave or draw.      | `WaitlistController`, `LotteryController` |
| Verify organizer’s deviceId via `AuthManager`. | `AuthManager`                             |

---

### **EventDB (Database)**

| **Responsibilities**                                                         | **Collaborators**                         |
| ---------------------------------------------------------------------------- | ----------------------------------------- |
| CRUD for events in Firestore.                                                | `EventController`                         |
| Atomically update embedded lists (waiting / invited / enrolled / cancelled). | `WaitlistController`, `LotteryController` |
| Query events by organizer or public status.                                  | `OrganizerController`                     |

---

---

## **Entrant Module**

### **EntrantProfileActivity (View)**

| **Responsibilities**                            | **Collaborators**   |
| ----------------------------------------------- | ------------------- |
| Show entrant profile details.                   | `ProfileController` |
| Allow profile editing and notification toggles. | `ProfileController` |

---

### **ProfileController (Controller)**

| **Responsibilities**                   | **Collaborators**        |
| -------------------------------------- | ------------------------ |
| Fetch and update entrant profile data. | `EntrantDB`              |
| Manage notification opt-in/out flags.  | `NotificationController` |
| Identify current deviceId.             | `AuthManager`            |

---

### **EntrantDB (Database)**

| **Responsibilities**                     | **Collaborators**                                       |
| ---------------------------------------- | ------------------------------------------------------- |
| CRUD for entrant docs keyed by deviceId. | `ProfileController`, `LotteryController`, `AuthManager` |

---

### **WaitlistController (Controller)**

| **Responsibilities**                          | **Collaborators**           |
| --------------------------------------------- | --------------------------- |
| Add/remove entrant from event’s waiting list. | `Event`, `EventDB`          |
| Validate registration window before join.     | `EventController`           |
| Attach deviceId and optional geolocation.     | `AuthManager`, `GeoService` |
| Update waitlist counters.                     | `EventController`           |

---

---

## **Organizer Module**

### **OrganizerDashboardActivity (View)**

| **Responsibilities**                          | **Collaborators**                        |
| --------------------------------------------- | ---------------------------------------- |
| Display organizer’s events and entrant lists. | `OrganizerController`, `EventController` |
| Allow running draws and viewing results.      | `LotteryController`                      |

---

### **OrganizerController (Controller)**

| **Responsibilities**                               | **Collaborators**            |
| -------------------------------------------------- | ---------------------------- |
| Manage organizer’s events (create, edit, publish). | `EventController`, `EventDB` |
| View waiting / invited / enrolled lists.           | `EventDB`                    |
| Run lottery draws & replacements.                  | `LotteryController`          |
| Verify role and ownership.                         | `AuthManager`                |

---

### **OrganizerDB (Database)**

| **Responsibilities**                            | **Collaborators**                    |
| ----------------------------------------------- | ------------------------------------ |
| CRUD organizer info keyed by deviceId.          | `OrganizerController`, `AuthManager` |
| Maintain event references created by organizer. | `EventDB`                            |

---

---

## **Lottery Module**

### **LotterySystem (Model)**

| **Responsibilities**                                                  | **Collaborators**                  |
| --------------------------------------------------------------------- | ---------------------------------- |
| Represent a lottery instance (draw metadata, sample size, timestamp). | `LotteryController`, `DrawService` |
| Manage invitation state transitions.                                  | `EventDB`                          |

---

### **LotteryController (Controller)**

| **Responsibilities**                                | **Collaborators**        |
| --------------------------------------------------- | ------------------------ |
| Run random draw on waiting list (respect capacity). | `DrawService`, `EventDB` |
| Create invitation entries in event doc.             | `EventDB`, `EntrantDB`   |
| Handle accept/decline & replacement draws.          | `EventDB`                |
| Notify entrants and organizer of results.           | `NotificationController` |
| Validate organizer permissions.                     | `AuthManager`            |

---

### **InvitationsInboxActivity (View)**

| **Responsibilities**                           | **Collaborators**              |
| ---------------------------------------------- | ------------------------------ |
| Display entrant’s invitations with countdowns. | `LotteryController`, `EventDB` |
| Allow entrant to accept or decline.            | `LotteryController`            |

---

### **DrawService (Utility)**

| **Responsibilities**                                 | **Collaborators**              |
| ---------------------------------------------------- | ------------------------------ |
| Randomly select entrants uniformly (no replacement). | `LotteryController`            |
| Return a replacement queue for declines.             | `LotteryController`, `EventDB` |

---

---

## **Notification Module**

### **NotificationController (Controller)**

| **Responsibilities**                  | **Collaborators**           |
| ------------------------------------- | --------------------------- |
| Send “win/lose/invite” notifications. | `FCMConnector`, `EntrantDB` |
| Handle organizer broadcast messages.  | `OrganizerController`       |
| Respect entrant opt-out settings.     | `EntrantDB`                 |

---

### **FCMConnector (Service)** *(optional mid-term)*

| **Responsibilities**                 | **Collaborators**        |
| ------------------------------------ | ------------------------ |
| Register and send FCM push messages. | `NotificationController` |
| Report delivery status (optional).   | —                        |

---

---

## **Supporting Utilities & Services**

### **QRService (Utility)**

| **Responsibilities**                      | **Collaborators**                        |
| ----------------------------------------- | ---------------------------------------- |
| Generate QR codes for event deep links.   | `EventController`, `OrganizerController` |
| Decode scanned QR to fetch event details. | `EventController`                        |

---

### **StorageConnector (Service)**

| **Responsibilities**                                     | **Collaborators**                        |
| -------------------------------------------------------- | ---------------------------------------- |
| Upload and retrieve event posters from Firebase Storage. | `EventController`, `OrganizerController` |

---

### **FirestoreConnector (Utility)**

| **Responsibilities**                              | **Collaborators**      |
| ------------------------------------------------- | ---------------------- |
| Initialize and provide shared Firestore instance. | All `*DB` classes      |
| Manage transactions and snapshot listeners.       | `EventDB`, `EntrantDB` |

---

### **GeoService (Optional Utility)**

| **Responsibilities**                             | **Collaborators**    |
| ------------------------------------------------ | -------------------- |
| Fetch device geolocation on join.                | `WaitlistController` |
| Validate entrant distance from event (optional). | `EventController`    |

---