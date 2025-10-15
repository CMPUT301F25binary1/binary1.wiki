## Profile 

### User

| Responsibilities | Collaborators |
|------------------|---------------|
| Store deviceId, name, email, phone number, roles and notification preferences|UserRepository |
| Update/delete profile||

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

###QRScannerActivity
| Responsibilities | Collaborators |
|------------------|---------------|


