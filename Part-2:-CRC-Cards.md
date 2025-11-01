## **Event Module**

### **Event (Model)**

| **Responsibilities**                                                                                     | **Collaborators**                      |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| Store event details (`title`, `description`, `capacity`, `dates`, `price`, `posterPath`, `qrSlug`, etc.) | `EventDB`, `Organizer`                 |
| Maintain lists (`waitingList`, `invitedList`, `enrolledList`, `cancelledList`) keyed by deviceId         | `EventController`, `LotteryController` |
| Enforce registration state (open / closed / filled)                                                      | `EventController`                      |

---

### **EventActivity / EventDetailActivity (View)**

| **Responsibilities**               | **Collaborators**    |
| ---------------------------------- | -------------------- |
| Display event details and poster   | `EventController`    |
| Allow entrant to join waiting list | `WaitlistController` |
| Show registration countdown        | `EventController`    |

---

### **EventController (Controller)**

| **Responsibilities**                       | **Collaborators**                         |
| ------------------------------------------ | ----------------------------------------- |
| Create, update, and publish events         | `Organizer`, `EventDB`                    |
| Generate and attach unique QR slug         | `QRService`                               |
| Manage poster upload/update                | `StorageConnector`                        |
| Provide event list (public + by organizer) | `EventDB`                                 |
| Handle waitlist counter updates            | `WaitlistController`, `LotteryController` |

---

### **EventDB (Database)**

| **Responsibilities**                                        | **Collaborators**                         |
| ----------------------------------------------------------- | ----------------------------------------- |
| CRUD for `Event` objects in Firestore                       | `EventController`                         |
| Persist internal lists (`waitingList`, `invitedList`, etc.) | `WaitlistController`, `LotteryController` |
| Query events by organizer or public status                  | `OrganizerController`                     |

---

---

## **Entrant Module**

### **Entrant (Model)**

| **Responsibilities**                                           | **Collaborators**                             |
| -------------------------------------------------------------- | --------------------------------------------- |
| Store entrant profile (name, email, phone, deviceId, fcmToken) | `EntrantDB`, `User`                           |
| Maintain participation history and notification preferences    | `LotteryController`, `NotificationController` |

---

### **EntrantProfileActivity (View)**

| **Responsibilities**                                    | **Collaborators**   |
| ------------------------------------------------------- | ------------------- |
| Display entrant profile info                            | `ProfileController` |
| Allow profile edits and notification preference toggles | `ProfileController` |

---

### **ProfileController (Controller)**

| **Responsibilities**                        | **Collaborators**        |
| ------------------------------------------- | ------------------------ |
| Fetch/update entrant profile                | `EntrantDB`              |
| Manage opt-in/opt-out notification settings | `NotificationController` |

---

### **EntrantDB (Database)**

| **Responsibilities**                                     | **Collaborators**                        |
| -------------------------------------------------------- | ---------------------------------------- |
| CRUD for entrant profiles in Firestore keyed by deviceId | `ProfileController`, `LotteryController` |

---

### **WaitlistController (Controller)**

| **Responsibilities**                                    | **Collaborators**             |
| ------------------------------------------------------- | ----------------------------- |
| Join/leave waiting list (validates registration period) | `Event`, `EventDB`, `AppAuth` |
| Attach deviceId and optional geolocation                | `GeoService`                  |
| Update event waitlist counters                          | `EventController`             |

---

---

## **Organizer Module**

### **Organizer (Model)**

| **Responsibilities**                   | **Collaborators**          |
| -------------------------------------- | -------------------------- |
| Represent event organizer via deviceId | `OrganizerDB`, `User`      |
| Maintain list of created event IDs     | `Event`, `EventController` |

---

### **OrganizerDashboardActivity (View)**

| **Responsibilities**                    | **Collaborators**                        |
| --------------------------------------- | ---------------------------------------- |
| Display organizer’s events and entrants | `OrganizerController`, `EventController` |
| Run lottery draw                        | `LotteryController`                      |

---

### **OrganizerController (Controller)**

| **Responsibilities**                          | **Collaborators**            |
| --------------------------------------------- | ---------------------------- |
| Manage organizer events (create/edit/publish) | `EventController`, `EventDB` |
| View waitlist/invited lists                   | `EventDB`                    |
| Run lottery and handle replacements           | `LotteryController`          |

---

### **OrganizerDB (Database)**

| **Responsibilities**                      | **Collaborators**     |
| ----------------------------------------- | --------------------- |
| CRUD organizer details keyed by deviceId  | `OrganizerController` |
| Track list of events created by organizer | `EventDB`             |

---

---

## **Lottery Module**

### **LotterySystem (Model)**

| **Responsibilities**                                      | **Collaborators**              |
| --------------------------------------------------------- | ------------------------------ |
| Manage draws, invitations, and replacements               | `LotteryController`, `EventDB` |
| Store draw metadata (timestamp, sample size, random seed) | `DrawService`                  |

---

### **LotteryController (Controller)**

| **Responsibilities**                   | **Collaborators**        |
| -------------------------------------- | ------------------------ |
| Run lottery draw (sample entrants)     | `DrawService`, `EventDB` |
| Send invitations to winners            | `NotificationController` |
| Handle accept/decline and replacements | `EventDB`, `EntrantDB`   |
| Notify organizer when capacity reached | `OrganizerController`    |

---

### **InvitationsInboxActivity (View)**

| **Responsibilities**         | **Collaborators**              |
| ---------------------------- | ------------------------------ |
| Display entrant invitations  | `LotteryController`, `EventDB` |
| Allow user to accept/decline | `LotteryController`            |

---

### **DrawService (Utility)**

| **Responsibilities**                | **Collaborators**   |
| ----------------------------------- | ------------------- |
| Randomly select entrants uniformly  | `LotteryController` |
| Ensure sampling without replacement | `EventDB`           |

---

---

## **Notification Module**

### **NotificationController (Controller)**

| **Responsibilities**                              | **Collaborators**           |
| ------------------------------------------------- | --------------------------- |
| Send notifications for lottery results (win/lose) | `FCMConnector`, `EntrantDB` |
| Handle organizer broadcast messages               | `OrganizerController`       |
| Respect entrant opt-out settings                  | `EntrantDB`                 |

---

### **FCMConnector (Service)**

| **Responsibilities**                | **Collaborators**        |
| ----------------------------------- | ------------------------ |
| Send push notifications to entrants | `NotificationController` |
| Register device tokens              | `EntrantDB`              |

---

---

## **AppAuth & Utilities**

### **AppAuth (Controller)**

| **Responsibilities**                        | **Collaborators**       |
| ------------------------------------------- | ----------------------- |
| Authenticate users anonymously via Firebase | `FirebaseAuthConnector` |
| Assign roles based on deviceId mapping      | `UserDB`                |
| Provide current user’s deviceId             | `DeviceService`         |

---

### **DeviceService (Utility)**

| **Responsibilities**                   | **Collaborators**     |
| -------------------------------------- | --------------------- |
| Retrieve Android device ID securely    | `AppAuth`             |
| Link device ID to user/entrant profile | `UserDB`, `EntrantDB` |

---

### **QRService (Utility)**

| **Responsibilities**              | **Collaborators**                        |
| --------------------------------- | ---------------------------------------- |
| Generate/scan QR codes for events | `EventController`, `OrganizerController` |
| Attach QR slug to event document  | `EventDB`                                |

---

### **StorageConnector (Service)**

| **Responsibilities**                              | **Collaborators**                        |
| ------------------------------------------------- | ---------------------------------------- |
| Upload/retrieve event posters in Firebase Storage | `EventController`, `OrganizerController` |

---

### **FirestoreConnector (Utility)**

| **Responsibilities**                       | **Collaborators**      |
| ------------------------------------------ | ---------------------- |
| Provide shared Firestore instance          | All `*DB` classes      |
| Manage snapshot listeners and transactions | `EventDB`, `EntrantDB` |

---

### **GeoService (Optional)**

| **Responsibilities**                         | **Collaborators**    |
| -------------------------------------------- | -------------------- |
| Fetch device location when joining waitlist  | `WaitlistController` |
| Verify entrant region eligibility (optional) | `EventController`    |

---
