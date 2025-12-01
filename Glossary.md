# **Event Lottery System – Glossary**

## **Application**

### Event Lottery System

A mobile application that allows entrants to sign up for events through a fair lottery system rather than first-come-first-serve. The system manages waiting lists, sampling (lottery selection), event details, notifications, and organizer administration. 

---

## **People**

### User

Any person or organization using the Event Lottery System. A user may be an entrant, organizer, or administrator.

### Entrant

A user who declares interest in joining an event by joining its waiting list. Entrants may be selected by the lottery and may accept or decline invitations.

### Organizer

A user who creates and manages events. Organizers control registration periods, see waiting-list entrants, run the lottery draw, send notifications, and manage accepted/cancelled participants.

### Administrator

A user with elevated privileges who oversees the system’s integrity. Administrators may remove events, profiles, images, organizers, and view logs for moderation.

---

## **Event Profile**

### Event

A scheduled activity with a name, description, date/time, venue, registration window, capacity, organizer, optional poster image, a waiting list of entrants, and a list of selected attendees.

### Event Poster

An optional promotional image uploaded by an organizer that provides visual information about an event.

### Registration Period

The interval between a registration start time and end time during which entrants may join the waiting list.

### Capacity

The maximum number of entrants who can be selected to attend an event.

### Waiting List

A list of entrants who have expressed interest in an event during its registration period.

### Selected Entrants

Entrants chosen by the lottery who are invited to confirm their attendance.

### Cancelled Entrants

Entrants who were invited to sign up but later cancelled, declined, or did not complete registration.

### Final Enrolled List

The list of users who accepted the invitation and registered successfully.

---

## **QR and Geolocation**

### QR Code

A scannable code that links directly to event details. Entrants may scan promotional QR codes to view event information and join the waiting list.

### QR Scanning

The process by which a device camera interprets a QR code to open the related event page.

### Geolocation

A device-reported location used to verify where an entrant joined the waiting list from.

### Geolocation Requirement

An optional setting that restricts or validates entrants based on their location when joining.

---

## **User Profile**

### Profile

A screen containing a user’s personal data such as name, email, optional phone number, and device ID (if applicable).

### Contact Information

A user’s private information (email and optional phone number) through which organizers or the system may contact them. 

### Device Identification

A method of identifying an entrant by their device, eliminating the need for a username and password.

### Profile Deletion

The act of permanently removing an entrant’s personal information and history from the system.

---

## **Processes**

### Join Waiting List

The action of an entrant registering their interest in an event during the valid registration window.

### Leave Waiting List

The action of withdrawing from the waiting list of an event.

### Filtering Events

The act of searching for events based on the entrant’s preferences, such as interests or availability.

### Lottery / Sampling

The process of randomly selecting a subset of entrants from the waiting list once the registration period closes. This determines who gets the opportunity to enroll.

### Replacement Sampling

The secondary draw that occurs when selected entrants decline or fail to sign up, allowing remaining entrants another chance.

### Invitation to Sign Up

A notification informing an entrant that they have been selected and inviting them to confirm participation.

### Accept Invitation

The act of confirming attendance in an event after being selected.

### Decline Invitation

The act of refusing an invitation to attend an event, thereby freeing up a spot for replacement sampling.

### Notification

A message sent to entrants or organizers to communicate lottery results, updates, invitations, cancellations, or system messages.

### Update Event Poster

The act of changing the existing poster image for an event.

### Cancel Entrant

An organizer’s action to remove an entrant who did not sign up in time or declined the invitation.

### Export Final List

The process by which organizers generate a CSV file containing the final enrolled attendees.

---

## **System Objects**

### Attendee

An entrant who has accepted a lottery invitation and fully registered for an event.

### Image

Any visual asset uploaded to an event, including posters or promotional graphics.

### Device ID

A unique identifier associated with a user’s device for login-less authentication.

### Notification Log

A record of all notifications sent to entrants, viewable by administrators for auditing.

---

## **Status Types**

### Registration Open

The state indicating that entrants may join the waiting list.

### Registration Closed

The state indicating that the waiting list is no longer accepting entrants and lottery sampling may begin.

### Selected

The state of an entrant who has been chosen by the lottery and notified.

### Declined

The status of an entrant who opted not to participate after being selected.

### Cancelled

A status assigned to entrants who did not complete sign-up or were removed by the organizer.

### Enrolled

The final status of entrants who accepted their invitation and completed registration.

---

## **Views**

### Event Details Screen

Displays event information, poster, registration period, and the option to join the waiting list. Accessible through QR code or browsing.

### Event List Screen

Shows all events that entrants can browse, filter, or join.

### Organizer Dashboard

Displays all events created by the organizer along with access to waiting lists, selected entrants, and final lists.

### Waiting List View

A list showing all entrants who joined an event.

### Geolocation Map View

Shows a map of where entrants joined from, if geolocation is enabled.

### Notification Settings Screen

Allows entrants to opt in or opt out of notifications.

### Final List Screen

Shows the final enrolled participants for the event.

### Admin Dashboard

Allows administrators to browse profiles, events, images, and remove items as necessary.

---

## **Popups**

### Notification Popup

A popup informing the user of lottery results, selection, cancellation, or organizer messages.

### Geolocation Popup

Allows users to view or confirm the location from which they joined the waiting list.

### Confirmation Popup

Appears when accepting or declining an invitation.

### Deletion Popup

Appears when deleting a profile or withdrawing from a waiting list.
