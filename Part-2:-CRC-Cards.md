## Profile 

###User(Model)

| Responsibilities | Collaborators |
|------------------|---------------|
| Store deviceId, name, email, phone number, roles and notification preferences|UserRepository |
| Update/delete profile|expose role checks|

### ProfileActivity

| Responsibilities | Collaborators |
|------------------|---------------|
| Display and edit profile fields, delete account and toggle the notification preferences|User  |
| | UserController|


### UserController

| Responsibilities | Collaborators |
|------------------|---------------|
| Load and save User, validate the edits made by the user if they update anything in their accounts.|  |
| Apply the notification preferences|User |
| | Notification Service|

