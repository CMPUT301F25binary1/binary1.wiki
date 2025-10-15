## Profile 

### User

| Responsibilities | Collaborators |
|------------------|---------------|
| Store deviceId, name, email, phone number, roles and notification preferences|UserRepository |
| Update/delete profile|Profile Activity|

### ProfileActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display and edit profile fields, delete account and toggle the notification preferences|User  |
| | UserController|


### UserController

| Responsibilities | Collaborators |
|------------------|---------------|
| Load and save User, validate the edits made by the user if they update anything in their accounts.| NotificationService|
| Apply the notification preferences|User |

## Events and Discovery

### Event
| Responsibilities | Collaborators |
|------------------|---------------|
| Keeps the event name, description, organizerId, schedule, capacity, price, status and counts| RegistrationWindow|
| Keeps the track of counts such as numbers on the waiting list, number selected in the lottery, number of confirmed attendees and cancellations| WaitingList|
| References to the poster image and QR code| Invitation|
| Open, close and update registration| EventRepository|
| Gives access to event details for display in the EventDetailActivity| ImageStorage
| Interacts with the WaitingList, LotteryEngine, and EventRepository to manage entrants, invitations, and database updates| QRCodeService| 

### RegistrationWindow
| Responsibilities | Collaborators |
|------------------|---------------|
| Open and close registration| Event|
| Check if the registration is currently open||
| Validate that the registration date makes sense before saving||


### EventListActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display a list of all available events| EventController|
| Allow users to click on an event to see if its full details||

### EventDetailActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Show the full details of a single event| EventController|
| Let users join or leave the waiting list for an event|WaitingListController|
|Display how many people are on the wait list|QRScannerActivity|

### EventController
| Responsibilities | Collaborators |
|------------------|---------------|
| Load event information from Firebase| Event Repository|
| Filter and sort events based on search options| WaitingList|
|| QRScannerActivity|

## Waiting List and Lottery

### WaitingList
| Responsibilities | Collaborators |
|------------------|---------------|
|Keep track of all entrants who have joined on event's waiting list| Event|
|Add or remove entrants when they join or leave|User|
|Allow only maximum entrants|GeoService|
||EventRepository|

### LotteryEngine
| Responsibilities | Collaborators |
|------------------|---------------|
|Randomly select a specific number of entrants from the waiting list|WaitingList|
|Create invitations for those selected entrants| Invitation|
|Save a record of the random draw to be fair|NotificationService|

### Invitation
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent an invitation sent to a selected entrant| Event|
| Track if an entrant accepted, cancelled or let the invitation expire|User|
| Move accepted entrants to the official attendee list|NotifcationService|

### LotteryDrawActivity
| Responsibilities | Collaborators |
|------------------|---------------|
|Let the organizers start the draw for an event| LoterryController|
|Shows a list of the selected entrants||
|Allow the organizers to redraw if needed||

## QR Codes, Posters and Location

### QRScannerActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Scan event QR codes| QRCodeService|QRCodeService|
| Open the event's detail page automatically|EventController|

### QRCodeService
| Responsibilities | Collaborators |
|------------------|---------------|
| Generate a unique QR code| Event|
| Decode the sanned QR code|QRScannerActivity|

### ImageStorage
| Responsibilities | Collaborators |
|------------------|---------------|
|Upload and store poster images|Event|
|Let organizers update posters| AdminManagementService|
|Let admin remove pictures if inappropriate||

### GeoService 
| Responsibilities | Collaborators |
|------------------|---------------|
|Record the location from which a user joins the waiting list|Waitinglist|
|Check whether an entrant meets the event’s location rules|Event|

## Organizer

### OrganizerDashboard
| Responsibilities | Collaborators |
|------------------|---------------|
|Shows a list of events created by the organizer| EventController|
|Allow organizers to edit or delete events|WaitingListController|
|Let organizers view waiting list details and maps and send messages to the entrants|NotificationController|

### EventEditorActivity
| Responsibilities | Collaborators |
|------------------|---------------|
|Let organizers create a new event or edit an existing event| EventController|
|Set registration dates, capacity and location settings|ImageStorage|
|Upload event posters and generate QR codes| NotificationController|

### WaitingListController
| Responsibilities | Collaborators |
|------------------|---------------|
|Show all entrants who joined an event's waiting list| WaitingList|
|Remove entrants who cancelled| GeoService|
|Display entrant location|

### NotificationController
| Responsibilities | Collaborators |
|------------------|---------------|
|Send notifications to entrants|NotificationService|
|Choose to send notifications to all or just a few selected individuals based on the need|Event|

## Notification and Exports

### NotificationService
| Responsibilities | Collaborators |
|------------------|---------------|
|Send messages when entrants are selected or not selected for an event|Event|
|Consider all users preference for notifications|Invitation|
|Keep a record of all notifications that were sent|AuditLog|
||User|

### CSVExporter
| Responsibilities | Collaborators |
|------------------|---------------|
| Export the final attendee list for an event in CSV format| Event|
| Include all relevant details of the event| EventRepository|

## Admin Management

### AdminConsoleActivity
| Responsibilities | Collaborators |
|------------------|---------------|
| Display all events, users and images for review|AdminManagementService|
| Allow the admin to remove inappropriate or outdated images||
| Show logs of notifications and organizer actions||

### AdminManagementService
| Responsibilities | Collaborators |
|------------------|---------------|
| Delete unnecessary events, profiles and images| EventRepository|
| Manage reports of policy violations by organizers| UserRepository|
| Review logs of notifications and lottery draws for fairness|ImageStorage|
||AuditLog|

### AuditLog 
| Responsibilities | Collaborators |
|------------------|---------------|
| Keep a record of all important actions such as draws, notifications, deletions etc.|NotificationService| 
| Allow the admin to review or search these records|LotteryEngine|
||AdminManagementService|

## Firebase and Data Storage

### EventRepository
| Responsibilities | Collaborators |
|------------------|---------------|
| Save, update, delete event information in Firebase| Event|
| Keep records of entrants, waiting lists and invitations|WaitingList|
| Provide filtered lists of open and upcoming event| Invitation|

### UserRepository
| Responsibilities | Collaborators |
|------------------|---------------|
| Store and update user profile, roles and preferences| User|
| Retrieve user information for logins and notifications| NotificationService|

### FirebaseConnecter
| Responsibilities | Collaborators |
|------------------|---------------|
| Connect the app to firebase and storage| UserRepository| 
| Handle reading and writing of all data| EventRepository|
