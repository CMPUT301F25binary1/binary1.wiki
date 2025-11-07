## Profile 

### User

| Responsibilities | Collaborators |
|------------------|---------------|
| Store deviceId, name, email, phone number, roles and notification preferences | UserRepository |
| Maintaining personal history (joined, selected, confirmed, cancelled) and favorites | History, FavoriteEvents |
| Accept or decline invitations and update status accordingly | Invitation, EventRepository |
| Update/delete profile and propagate changes to dependent records | UserController |
| Exposing read-only profile data to Activities (Profile, EventDetail, Admin views) | ProfileActivity, EventDetailActivity, AdminConsoleActivity |

### ProfileActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display and edit profile fields, delete account, and toggle notification preferences | User |
| Validate required fields locally before submit and surface inline errors | UserController |
| Persist edits and refresh UI after save/delete | UserController |
| Show verification status or role badges if applicable | User |
| Route to privacy/notification settings screens if needed | UserController |

### UserController

| Responsibilities | Collaborators |
|------------------|---------------|
| Load and save User; validate edits (required fields, formats, uniqueness by email/phone) | User, UserRepository |
| Apply notification preferences and persist them | NotificationService |
| Trigger account deletion workflow (soft-delete + cascade cleanups) | AdminManagementService, UserRepository |
| Supply ProfileActivity with current user data and update callbacks | ProfileActivity |
| Enforce role-based access for organizer/admin features | UserRepository |


## Events and Discovery

### Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Keep event metadata: name, description, organizerId, schedule, capacity, price, status | EventRepository |
| Track counts: waiting list size, selected, confirmed, cancellations | WaitingList |
| Reference poster image and QR code; provide URLs/ids for display | ImageStorage, QRCodeService |
| Provide read-models for list cards and detail pages | EventController |
| Expose registration state derived from RegistrationWindow and current time | RegistrationWindow |

### RegistrationWindow

| Responsibilities | Collaborators |
|------------------|---------------|
| Opening and closing registration | Event |
| Check if registration is currently open | EventController |
| Validate that the registration date makes sense before saving | EventEditorActivity |

### EventListActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display a list of all available events with search, filters, and sorting | EventController |
| Support quick actions (favorite/unfavorite) and state badges | FavoriteEvents, EventController |
| Navigate to EventDetailActivity | EventController |

### EventDetailActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Show the full details of a single event (poster, QR, schedule, counts) | EventController, ImageStorage, QRCodeService |
| Let users join or leave the waiting list for an event | WaitingListController |
| Display how many people are on the waiting list and user’s own status | WaitingList |
| Toggle favorite status and reflect state immediately | FavoriteEvents |
| Show invitation state (selected/accepted/expired) when applicable | Invitation |

### EventController

| Responsibilities | Collaborators |
|------------------|---------------|
| Load event information from Firebase and map to UI view models | EventRepository |
| Filter and sort events based on search options (date, distance, price, favorites) | GeoService, FavoriteEvents |
| Enforce visibility rules (cancelled/hidden) before exposing to UI | AdminManagementService |
| Provide detail data and live updates to EventDetailActivity | EventRepository |


## Waiting List and Lottery

### WaitingList

| Responsibilities | Collaborators |
|------------------|---------------|
| Keep track of all entrants who have joined an event’s waiting list | Event |
| Add or remove entrants when they join or leave; prevent duplicates | User |
| Enforce maximum entrants and maintain counts (waiting, selected, confirmed) | EventRepository |
| Provide efficient queries for UI (is user on list? rank? total?) | EventController |

### WaitingListController

| Responsibilities | Collaborators |
|------------------|---------------|
| On join: check registration window, geo rule, capacity, and duplicates before adding | RegistrationWindow, GeoService, WaitingList |
| On leave: remove entrant and update counts atomically | WaitingList |
| Organizer actions: view entrants, remove cancellations/no-shows, view map | WaitingList, GeoService |
| Persist changes and emit signals for UI refresh | EventRepository |

### LotteryEngine

| Responsibilities | Collaborators |
|------------------|---------------|
| Randomly select a specific number of entrants from the waiting list | WaitingList |
| Creating invitations for selected entrants | Invitation |
| Save a record of the random draw for fairness | AuditLog |
| Provide rollback or redraw capability if permitted | LotteryDrawActivity |

### Invitation

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent an invitation sent to a selected entrant and track its lifecycle | Event, User |
| Move accepted entrants to the confirmed attendee list; release slots on decline/expiry | WaitingList, EventRepository |
| Triggering the appropriate notifications at each state change | NotificationService |

### LotteryDrawActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Let the organizers start the draw and preview selected entrants | LotteryEngine |
| Showing a list of selected entrants and allow redraw if needed | LotteryEngine, AuditLog |
| Confirm issuance of invitations and trigger notifications | Invitation, NotificationController |


## QR Codes, Posters and Location

### QRScannerActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Scanning event QR codes and decode payload securely | QRCodeService |
| Open the event’s detail page automatically after decode | EventController |

### QRCodeService

| Responsibilities | Collaborators |
|------------------|---------------|
| Generating a unique QR code for each event | Event |
| Decoding the scanned QR code and validate integrity | QRScannerActivity |

### ImageStorage

| Responsibilities | Collaborators |
|------------------|---------------|
| Upload and store poster images; provide signed URLs/thumbnails | Event |
| Let organizers update posters and admins remove inappropriate images | EventEditorActivity, AdminManagementService |
| Enforce size/type constraints and retention policies | AdminManagementService |

### GeoService

| Responsibilities | Collaborators |
|------------------|---------------|
| Recording the location from which a user joins the waiting list | WaitingList |
| Check whether an entrant meets the event’s location rules | Event |
| Provide map markers/tiles for organizer view | WaitingListController |


## Organizer

### OrganizerDashboard

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the organizer’s main interface. | CreateNewEvent |
| Provide navigation to “Create New Event”, “Current Events”, and “Lottery”.| CurrentEvents |
| Central hub for managing organizer actions. | SamplingAndReplacement |

### CreateNewEvent

| Responsibilities | Collaborators |
|------------------|---------------|
| Capture event details such as name, description, time, and registration dates. | OrganizerDashboard |
| Enable or disable participant replacement options. | SetLimitPopup|
| Trigger event creation and validation. | CurrentEvents |
| Open the "Set limit" pop up if participant limit is specified | |

### SetLimitPopup

| Responsibilities | Collaborators |
|------------------|---------------|
| Allow organizer to input or edit the number of entrants allowed in an event. | CreateNewEvent |
| Validate limit values and save to the event setup. |  |
| Return updated limit back to the event creation form. |  |

### CurrentEvents

| Responsibilities | Collaborators |
|------------------|---------------|
| Display list of ongoing and upcoming events. | OrganizerDashboard |
| Allow selection of an event for update, viewing details, or entrant management. | UpdateEventDetails |
| Route to UpdateEventDetails or ViewEventDetails. | ViewEventDetails |

### UpdateEventDetails

| Responsibilities | Collaborators |
|------------------|---------------|
| Allow editing of existing event data (title, time, location, etc.) | CurrentEvents |
| Enable toggling of replacement and population limits. | EventRepository |
| Commit updated event details back to the system. | |

### ViewEventDetails

| Responsibilities | Collaborators |
|------------------|---------------|
| Display a summary of a selected event. | CurrentEvents | 
| Provide links to chosen, cancelled, and waiting entrant lists. | ViewChosenEntrants |
| Show event QR code and registration information. | ViewCancelledEntrants |
| | ViewWaitingEntrants |
| | FinalEntrants|

### ViewChosenEntrants

| Responsibilities | Collaborators |
|------------------|---------------|
| Show list of selected entrants for the event. | NotificationPopup |
| Allow organizer to send notifications to chosen entrants. |
| Route to “Notification Pop-up” for confirmation. |

### NotificationPopup

| Responsibilities | Collaborators |
|------------------|---------------|
| Display confirmation dialog for sending notifications. | ViewchosenEntrants |
| Send out success/failure messages based on organizer’s confirmation. | ViewwaitingEntrants |
| Trigger backend notification logic. |

### ViewwaitingEntrants

| Responsibilities | Collaborators |
|------------------|---------------|
| Display entrants currently on the waiting list. | ViewMapPopup |
| Allow viewing map pop-up to locate entrants. | NotificationPopup |
| Allow sending notifications to entrants promoted from waiting list. |  

### ViewMapPopup

| Responsibilities | Collaborators |
|------------------|---------------|
| Show entrants’ locations visually on a map.| ViewWaitingEntrants |
| Help organizer understand spatial distribution of participants.|
| Provide navigation back to the waiting list.|

### ViewCancelledEntrants

| Responsibilities | Collaborators |
|------------------|---------------|
| Display list of entrants who cancelled or were removed. | SamplingandReplacement |
| Allow replacements to be drawn from replacement pool. | ViewWaitingEntrants |
| Update the waiting or final lists accordingly. |

### SamplingAndReplacement

| Responsibilities | Collaborators |
|------------------|---------------|
| Handle participant sampling and replacement logic. | OrganizerDashboard |
| Display selected participants and replacement pool. | ViewCancelledEntrants |
| Integrate sampling parameters (number of samples, replacement count). | 
| Route results to entrant lists. |

### FinalEntrantsList

| Responsibilities | Collaborators |
|------------------|---------------|
| Display the final list of accepted entrants after sampling or updates. | ViewChosenEntrants |
| Allow downloading or exporting the final list. | DownloadNotificationPopup |
| Provide confirmation of completion to organizer. |

### DownloadNotificationPopup 

| Responsibilities | Collaborators |
|------------------|---------------|
| Confirm successful download of final entrants list. | FinalEntrantList |
| Display success message and navigation options. |



## Admin Management

### AdminConsoleActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display all events, users, and images for review | AdminManagementService |
| Allow the admin to remove inappropriate or outdated images | AdminManagementService |
| Show logs of notifications, lottery draws, deletions, and edits | AuditLog |

### AdminManagementService

| Responsibilities | Collaborators |
|------------------|---------------|
| Delete unnecessary events, profiles, and images; disable abusive users | EventRepository, UserRepository, ImageStorage |
| Manage reports of policy violations by organizers and entrants | UserRepository, AuditLog |
| Review logs of notifications and lottery draws for fairness; perform remedial actions | AuditLog, LotteryEngine |

### AuditLog

| Responsibilities | Collaborators |
|------------------|---------------|
| Keep a record of all important actions such as draws, notifications, deletions, and profile changes | NotificationService, LotteryEngine, AdminManagementService |
| Allow the admin to review or search these records | AdminConsoleActivity |


## Firebase and Data Storage

### EventRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Save, update, and delete event information in Firebase | Event |
| Keep records of entrants, waiting lists, invitations, and counts | WaitingList, Invitation |
| Provide filtered lists of open and upcoming events and by organizer or favorite | EventController |
| Support atomic updates for selection/accept/decline flows | LotteryEngine, Invitation |

### UserRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Store and update user profile, roles, and preferences | User |
| Retrieve user information for logins and notifications; soft-delete accounts | NotificationService |
| Provide role/permission data for gating organizer/admin screens | OrganizerDashboard, AdminConsoleActivity |

### FirebaseConnector

| Responsibilities | Collaborators |
|------------------|---------------|
| Connect the app to Firebase and Storage; initialize SDKs/auth | UserRepository |
| Handle reading and writing of all data; provide references and offline cache hints | EventRepository |
| Surface errors, retries, and network state to repositories/services | EventRepository, UserRepository |

### FavouriteEvents
Responsibilities | Collaborators
-- | --
Keep track of events marked as favorites by the user | User
Add or remove events from the favorite list | EventController
Persist favorites in Firebase or local cache | EventRepository
Expose favorite status to EventListActivity and EventDetailActivity | EventListActivity, EventDetailActivity
Provide queries like “get all favorite events” for discovery | EventController

### History

Responsibilities | Collaborators
-- | --
Maintain records of user’s past participation: joined, selected, confirmed, cancelled | User
Record timestamps and event references for each history entry | EventRepository
Provide historical summaries to ProfileActivity | ProfileActivity
Allow filtering by status or date for analytics or display | EventController
Sync updates when events or user data change | UserRepository

### NotificationService
Responsibilities | Collaborators
-- | --
Send and manage notifications (email, push, in-app) for users and organizers | NotificationController
Handle templates for invitation, confirmation, cancellation, and system alerts | Invitation, LotteryEngine
Manage subscription preferences (on/off toggles, categories) | UserController
Record sent notifications for auditing | AuditLog
Retry or queue notifications when network is unavailable | FirebaseConnector

### NotificationController
Responsibilities | Collaborators
-- | --
Interface between UI actions and NotificationService | NotificationService
Validate recipient roles and notification type before sending | UserRepository
Trigger appropriate notification flows from organizer actions | ViewChosenEntrants, ViewWaitingEntrants, LotteryDrawActivity
Display status (success/failure) popups to user or organizer | NotificationPopup
Report notification activity to AuditLog for traceability | AuditLog