# Model
## Member
Representation of a user on the system that stores all of the user data used in logging in, group memberships, assigning of chores, and user settings.

| Input                  | Type          | Required?     | Notes         |
| ---------------------- |:-------------:|:-------------:|:-------------:|
| Email address          | string        | Yes           | More than one user cannot have the same email address     |
| Password               | string        | Yes           | Must be between 6 and 20 alphanumeric characters |
| Repeat password        | string        | Yes           | Must match other password field in order to create a new member account |
| Display name           | string        | Yes           | Defaults to name on email address |
| Color choice           | string        | Yes           | Defaults to random HEX color from a palette of 8 colors (TBD) |
| Weekly chore point goal| int           | No            |               |
## Chore
Representation of a single chore that stores the chore information to be used when creating a new chore card.

| Input                  | Type          | Required?     | Notes         |
| ---------------------- |:-------------:|:-------------:|:-------------:|
| Name                   | string        | Yes           | Must be unique in respects to other chores in the group |
| Monthly                | boolean       | Yes           |               |
| Size                   | int           | Yes           | Determines how many points a chore is worth. Possible values: 1, 2, or 3. This is only required for **weekly** chores |
| Description            | string        | No           |                |
## Group
Representation of a group, that contains all of the a group’s membership and chores. 

| Input                  | Type          | Required?     | Notes         |
| ---------------------- |:-------------:|:-------------:|:-------------:|
| Name            | string                   | Yes       | Does not have to be unique with respects to other group names or groupID.      |
| GroupID         | string                   | Yes       | System creates a random alphanumeric string of six characters. Users can choose to change to another randomized alphanumeric string in the group settings. Must always be unique for every group.|
| Membership list | array (of Member objects)| Yes       |               |
| Color list      | array (of Chore objects) | Yes       |               |
| Calendar        | array (of Chore cards)   | Yes       |               |
| Repeat Weekly Chore Assignments| boolean | Yes | This option will repeat the previous week's chores and assign them to the same people who did them last week, on the same days. True means that it will repeat, false will mean that the chores will reset each week and the group members must reassign themselves chores|
## Chore Card
Representation of a chore, used in the weekly/monthly view, people assign chores to themselves by dragging and dropping chore cards to their row in the calendar view. 

| Input                  | Type          | Required?     | Notes         |
| ---------------------- |:-------------:|:-------------:|:-------------:|
| Chore                  | Chore object  | Yes           |               |
| Due date               | string        | No            |               |
| Assigned member        | Member object | Yes           |               |
| Completion status      | string        | Yes           | This should only be "completed," "incomplete," or "overdue." |

# View
Elements are based off of material-ui/materialize components: [http://www.material-ui.com/](http://www.material-ui.com/) & [http://materializecss.com/ ](http://materializecss.com/ )
## Navigation
This navigation bar on the left-hand side of the page will be the main navigational UI element that users will use to move between pages on the website. When logged in, the navigation bar will have links to the weekly and monthly calendars, a user’s group page, the user’s own profile and settings page, and a logout button. When not logged in, the navigation bar will have a link to sign-up for an account.

* State
  - User authentication listener
* Elements
  - Dropdown menu
  - Toolbar
  - Sign out button
## Login Page
The page where users can sign into an existing account, or to create a new account. It will consist of text boxes for account info input, a button to login, and a link to register for a new account.

* State
  - User authentication status 
* Elements
  - Error text
  - Text field
  - Sign in button
  - Sign up button
## Join/Create Group Page
After logging in, if the user is not part of a group, they can join a group with a groupID, or create a new group.

* State
  - User authentication
  - GroupID
* Elements
  - Create group button
  - Join group button
  - RoomID text
## Weekly Calendar Page
This is the first page that the user will be directed to if they are logged in and a part of a group. It will display the view of the current week with all assigned chores that have the weekly type (as opposed to monthly type). Users self-assign themselves chores on this page. Chores can be marked as completed, which increases their weekly chore points.  Once assigned, the chores repeat themselves every week on the same day, with the same person, if "Repeat Weekly Chore Assignments" is set to true. 

* State
  - Calendar chores
* Elements
  - Calendar
  - Chore card
  - Completion button
  - Confirmation dialog
  - Edit chore button
  - Weekly chore goal progress bar 
## Monthly Calendar Page
On this page, users will see a monthly view of chores. It acts in an identical manner to the weekly calendar page except this page only will show chores that have been set to the monthly type. The only other difference between this and the weekly calendar page is that it does not display the chore goals progress for the user (since the chore goals are only for weekly chore goals).

* State
  - Monthly chore
* Elements
  - Calendar
  - Chore card
  - Completion button
  - Confirmation dialog
  - Edit chore button
## Group Settings Page
This page accesses the settings for a group and allow them to change. This page will incorporate a secondary navigation bar that appears next to the primary bar and will have links for users to access the group settings, and group chores list. When clicking on the main navigation link for the group page, it will first direct user to the chore list view. From this view, any group member can add, remove, or edit their group’s chores. On the group settings view, any group member can change the group settings (such as the weekly point goal, add/remove members, generate new groupID, etc.).

* State
  - Group settings (unique by groupID)
* Elements
  - Dropdown
  - Text field
  - User
  - Pop-up
  - Save button
## User Settings Page
This page will allow the user data to change certain information about the user. The user can choose their color from a set of 8 colors that we will determine later on. There will be text fields where the user can change their display name. The user can also change their password and/or email from this page. 

* State
  - User settings (unique by userID)
* Elements
  - Dropdown
  - Text field
  - Pop-up
  - User
  - Save button  
# Controller
Each component will handle it’s own pulling and pushing of data from Firebase. There are two global instances in which data is acquired from Firebase to be used across multiple components. A default user authentication check from Firebase will occur in App.js, and from there, that information will be passed to each child route. The room/group data will be pulled once upon entering the room component (by default, weekly calendar view), which will be a check from App.js and then passed down to the relevant room components. 
## Firebase Calls
### Check User Auth Listener
| Input         | Output        |
| ------------- |:-------------:|
|    N/A        | **True**: User data object, **False**: null |

### Get Group 
| Input         | Output        |
| ------------- |:-------------:|
|    GroupID (String)        | Group object containing data on current members, setting, and chores |