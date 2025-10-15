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

###RegistrationWindow
