# **Event**

### Event (Model)

| **Responsibilities**                                                                                          | **Collaborators**                     |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| Stores event details (title, description, capacity, registration period, location, price, posterPath, qrSlug) | EventController, EventDB              |
| Maintains event state (draft, published, closed)                                                              | LotterySystem, Organizer              |
| Tracks counters (waitlist, invited, enrolled, canceled)                                                       | EventController                       |
| Provides access to related collections (waitlist, invitations)                                                | WaitlistController, LotteryController |

---

### EventActivity / EventDetailActivity (View)

| **Responsibilities**                          | **Collaborators**                           |
| --------------------------------------------- | ------------------------------------------- |
| Displays event details and poster image       | EventController, StorageConnector           |
| Allows entrants to join or leave the waitlist | WaitlistController                          |
| Displays countdown for registration period    | EventController                             |
| Navigates to QR scanner or invitations view   | QRScannerActivity, InvitationsInboxActivity |

---

### EventController (Controller)

| **Responsibilities**                             | **Collaborators**                     |
| ------------------------------------------------ | ------------------------------------- |
| Create, update, and publish events               | Organizer, EventDB                    |
| Generate and attach unique QR slug               | QRService                             |
| Manage poster upload/update                      | StorageConnector                      |
| Provide event lists (public or by organizer)     | EventDB, OrganizerController          |
| Handle counter updates after join/leave or draws | WaitlistController, LotteryController |

---

### EventDB (Database)

| **Responsibilities**                           | **Collaborators**                 |
| ---------------------------------------------- | --------------------------------- |
| CRUD operations for event objects in Firestore | EventController                   |
| Update event counters atomically               | LotterySystem, WaitlistController |
| Query events by organizer or public status     | OrganizerController               |

---

### StorageConnector (Service)

| **Responsibilities**                           | **Collaborators**                    |
| ---------------------------------------------- | ------------------------------------ |
| Upload and retrieve event poster images        | OrganizerController, EventController |
| Store exported CSV files for enrolled entrants | ExportService                        |
| Provide signed URLs for file access            | OrganizerController                  |

---

# **Entrant**

### Entrant (Model)

| **Responsibilities**                                            | **Collaborators**      |
| --------------------------------------------------------------- | ---------------------- |
| Stores entrant profile (name, email, phone, deviceId, fcmToken) | ProfileDB, AppAuth     |
| Maintains event participation history                           | HistoryDB              |
| Manages notification preferences (opt-in/out)                   | NotificationController |

---

### EntrantProfileActivity (View)

| **Responsibilities**                                     | **Collaborators**            |
| -------------------------------------------------------- | ---------------------------- |
| Displays entrant’s profile information                   | ProfileController, ProfileDB |
| Allows profile edits and notification preference changes | ProfileController            |
| Shows participation history                              | HistoryDB                    |

---

### ProfileController (Controller)

| **Responsibilities**                       | **Collaborators**      |
| ------------------------------------------ | ---------------------- |
| Fetch and update entrant profile           | ProfileDB              |
| Handle opt-in/opt-out notification setting | NotificationController |
| Display event history                      | HistoryDB              |

---

### ProfileDB (Database)

| **Responsibilities**                 | **Collaborators**      |
| ------------------------------------ | ---------------------- |
| CRUD operations for entrant profiles | ProfileController      |
| Store FCM tokens for notifications   | NotificationController |

---

### WaitlistController (Controller)

| **Responsibilities**                                        | **Collaborators**          |
| ----------------------------------------------------------- | -------------------------- |
| Join or leave event waitlist (validate registration window) | Event, WaitlistDB, AppAuth |
| Attach device ID and optional geolocation                   | GeoService                 |
| Update event waitlist counters                              | EventController            |

---

### WaitlistDB (Database)

| **Responsibilities**                                        | **Collaborators**   |
| ----------------------------------------------------------- | ------------------- |
| Store entrants who joined the waitlist                      | WaitlistController  |
| Track entrant status (waiting, invited, enrolled, declined) | LotterySystem       |
| Provide queries for organizers to view entrants             | OrganizerController |

---

# **Organizer**

### Organizer (Model)

| **Responsibilities**                      | **Collaborators**      |
| ----------------------------------------- | ---------------------- |
| Stores organizer account info and roles   | OrganizerDB, AppAuth   |
| Manages list of events created            | Event, EventController |
| Handles permissions for editing and draws | LotterySystem          |

---

### OrganizerDashboardActivity (View)

| **Responsibilities**                               | **Collaborators**                    |
| -------------------------------------------------- | ------------------------------------ |
| Displays all events owned by organizer             | OrganizerController, EventController |
| Shows waiting, invited, and enrolled entrant lists | WaitlistController, LotterySystem    |
| Allows running lottery draw and CSV export         | LotterySystem, ExportService         |

---

### OrganizerController (Controller)

| **Responsibilities**                                      | **Collaborators**               |
| --------------------------------------------------------- | ------------------------------- |
| Manage organizer’s events (create, edit, delete, publish) | EventDB, EventController        |
| View entrants in waitlist or invited lists                | WaitlistDB                      |
| Run lottery draws and replacements                        | LotterySystem                   |
| Export final enrolled list to CSV                         | ExportService, StorageConnector |

---

### OrganizerDB (Database)

| **Responsibilities**                  | **Collaborators**   |
| ------------------------------------- | ------------------- |
| CRUD organizer details                | OrganizerController |
| List events created by this organizer | EventDB             |

---

# **Admin**

### Admin (Model)

| **Responsibilities**              | **Collaborators**        |
| --------------------------------- | ------------------------ |
| Represents system administrator   | AdminController, AppAuth |
| Stores privileges and access logs | AuditLogDB               |

---

### AdminDashboardActivity (View)

| **Responsibilities**                               | **Collaborators**                   |
| -------------------------------------------------- | ----------------------------------- |
| Displays all events, profiles, and uploaded images | AdminController, EventDB, ProfileDB |
| Allows admin to remove or suspend users and events | AdminController                     |
| Shows notification logs                            | NotificationController              |

---

### AdminController (Controller)

| **Responsibilities**                    | **Collaborators**               |
| --------------------------------------- | ------------------------------- |
| Remove events, organizers, and entrants | EventDB, OrganizerDB, ProfileDB |
| Browse and filter uploaded images       | StorageConnector                |
| View and review notification logs       | NotificationLogDB               |
| Suspend organizers violating policy     | AppAuth                         |

---

### AuditLogDB (Database)

| **Responsibilities**                     | **Collaborators**              |
| ---------------------------------------- | ------------------------------ |
| Store system logs and draw audit records | AdminController, LotterySystem |
| Provide searchable moderation history    | AdminController                |

---

# **LotterySystem**

### LotterySystem (Model)

| **Responsibilities**                                | **Collaborators**                      |
| --------------------------------------------------- | -------------------------------------- |
| Manages draws, invitations, and replacements        | LotteryController, WaitlistDB, EventDB |
| Stores draw metadata (timestamp, sample size, seed) | DrawService                            |
| Handles fairness and replacement logic              | DrawService                            |

---

### LotteryController (Controller)

| **Responsibilities**                              | **Collaborators**                    |
| ------------------------------------------------- | ------------------------------------ |
| Run lottery draw and select entrants              | DrawService, WaitlistDB, EventDB     |
| Send invitations and track responses              | InvitationDB, NotificationController |
| Handle replacements when invited entrants decline | WaitlistDB, InvitationDB             |
| Notify organizers when event is full              | OrganizerController                  |

---

### InvitationsInboxActivity (View)

| **Responsibilities**                     | **Collaborators**               |
| ---------------------------------------- | ------------------------------- |
| Displays list of invitations for entrant | LotteryController, InvitationDB |
| Allows user to accept or decline         | LotteryController               |
| Shows expiry countdown                   | InvitationDB                    |

---

### InvitationDB (Database)

| **Responsibilities**                           | **Collaborators** |
| ---------------------------------------------- | ----------------- |
| Store invitation details and expiry timestamps | LotteryController |
| Track acceptance/decline/expired status        | LotteryController |

---

### DrawService (Utility)

| **Responsibilities**                             | **Collaborators** |
| ------------------------------------------------ | ----------------- |
| Randomly select entrants uniformly from waitlist | LotteryController |
| Ensure sampling without replacement              | WaitlistDB        |
| Return ranked queue for replacements             | LotteryController |

---

### NotificationController (Controller)

| **Responsibilities**                   | **Collaborators**     |
| -------------------------------------- | --------------------- |
| Send notifications for lottery results | FCMConnector, Entrant |
| Handle organizer broadcast messages    | OrganizerController   |
| Respect entrant opt-out settings       | ProfileDB             |

---

### FCMConnector (Service)

| **Responsibilities**                 | **Collaborators**      |
| ------------------------------------ | ---------------------- |
| Register and send push notifications | NotificationController |
| Report delivery results              | NotificationLogDB      |

---

### NotificationLogDB (Database)

| **Responsibilities**                  | **Collaborators**                       |
| ------------------------------------- | --------------------------------------- |
| Record notification delivery outcomes | NotificationController, AdminController |

---

# **AppAuth**

### AppAuth (Controller)

| **Responsibilities**                                 | **Collaborators**      |
| ---------------------------------------------------- | ---------------------- |
| Authenticate users via Firebase (anonymous or email) | FirebaseAuthConnector  |
| Assign and manage roles (entrant, organizer, admin)  | OrganizerDB, ProfileDB |
| Return active user session and device ID             | DeviceService          |
| Guard access to actions based on role                | All Controllers        |

---

### FirebaseAuthConnector (Service)

| **Responsibilities**                                | **Collaborators**                    |
| --------------------------------------------------- | ------------------------------------ |
| Connects to Firebase Authentication                 | AppAuth                              |
| Handles sign-in, sign-out, and role claim retrieval | AdminController, OrganizerController |

---

### DeviceService (Utility)

| **Responsibilities**                | **Collaborators**           |
| ----------------------------------- | --------------------------- |
| Retrieve Android device ID securely | AppAuth, WaitlistController |
| Link device ID to entrant profile   | ProfileDB                   |

---

# **Supporting Services**

### FirestoreConnector

| **Responsibilities**                        | **Collaborators**                 |
| ------------------------------------------- | --------------------------------- |
| Initialize and manage Firestore references  | All DB classes                    |
| Provide transactions and snapshot listeners | EventDB, WaitlistDB, InvitationDB |

---

### GeoService (Optional)

| **Responsibilities**                 | **Collaborators**  |
| ------------------------------------ | ------------------ |
| Fetch device geolocation on join     | WaitlistController |
| Validate entrant distance from event | EventDB            |

---

### QRService

| **Responsibilities**         | **Collaborators**                    |
| ---------------------------- | ------------------------------------ |
| Generate and decode QR codes | EventController, OrganizerController |
| Attach QR slugs to events    | EventDB                              |

---

### ExportService

| **Responsibilities**                   | **Collaborators**   |
| -------------------------------------- | ------------------- |
| Generate CSV list of enrolled entrants | OrganizerController |
| Upload to Firebase Storage             | StorageConnector    |

---

### HistoryDB

| **Responsibilities**                | **Collaborators**          |
| ----------------------------------- | -------------------------- |
| Track entrant participation results | Entrant, LotteryController |
| Provide history to profile screen   | ProfileController          |