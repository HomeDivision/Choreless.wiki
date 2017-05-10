The primary type of testing for our web application will be manual testing. With our team having no prior experience using automation testing tools for web applications, we agreed that with the short time span of the project, it might take too much time to learn the automation tools rather than developing the actual application. Although manual testing can be tedious, the smaller scale of our web application will help alleviate some of the scalability issues that manual testing can generate. 

# Verification Process
For our application, our code repository will consist of three primary branches: an individual branch that each developer will have, a test branch, and a production branch. Our testing and build process will incorporate these branches in the following manner:
  - All primary development will be done on the local branch of each developer
  - When a developer has completed a feature or is ready to push a change, it will first be pushed to the test branch
  - Before pushing to the test branch, that developer must run all tests for the features/pages that they changed (tests are specified below)
  - If a test does not pass, that developer may not push to the test branch and must refactor their code until it passes all of the tests
  - Once the developer has confirmed that all of the tests run on their branch, they may push to the test branch
  - After pushing to the test branch, the developer must inform both Albert and Thomas that they have pushed to test branch
  - Albert and Thomas will then re-run the manual tests to ensure that they are working in addition to other integration tests depending on what code was pushed
  - If the code does not pass all of the tests, Albert or Thomas will rollback the test branch to before the push and the developer must refactor their code again
  - Once the code does pass all tests, Albert or Thomas will merge and push the test branch to the production branch

## Test Types
For each requirement, tests will be marked under one of these categories:

**Integration Test:**
Requirements marked with this test will be tested to ensure that that they work with other features within the application (e.g. creating a new chore list updates the list of chores available for chore cards).

**Manual Unit Test:**
Requirements marked with this test will be tested to ensure that they meet all of the requirements and that the feature works on the specific page that it is on.

**UI/UX Test:**
Requirements marked with this test will ensure that things such as visual looks and aesthetics match with the design requirements.

# Testing Steps
The following tables include the basic test steps for each feature or page for our application

## Landing Page
**Requirement:** Explains what this web application does and key features of the application and includes a summary of the problem statement and mission statement

UI/UX Test
  - Confirm that a description of Choreless exists on the page
  - Confirm that the description covers both the mission statement and problem statement
  - Confirm that it meets style guidelines

**Requirement:** Button that links to registration page for new users

UI/UX Test
  - Confirm existence of button
Manual Unit Test
  - Confirm that the link goes to the registration page

**Requirement:** Text hyperlink to login page for existing users

UI/UX Test
  - Confirm existence of hyperlink
Manual Unit Test
  - Confirm that the link goes to the login page

## Login Feature
**Requirement:** User is able to log into the service using an email and password that matches the login credentials of an existing account

Integration Test
  - User can log into the web app from the login page using the test account
Manual Unit Test
  - Confirm that the test account is able to log in
**Requirement:** User is able to reset their password through an online system using the email address associated with their account

Integration Test
  - Reset the password on an existing account works sucessfully
  - Login and logout to confirm that the password successfully reset
Manual Unit Test
  - An  email for password reset email should be sent by the system
  - Confirm that password can be reset
  - New passwords must meet the  password minimum security requirements
    - Password must be between 6 and 20 alphanumeric characters 
    - An error message should display if a bad password is given
  - Logging in with an invalid email account should result in a failed login attempt
## Registration Feature
**Requirement:** User is able to register for a new account with the service which requires an email address, nickname, and password
  - The email address must be a valid email address format
  - The email address that the user inputs must not already be associated with another account
  - The nickname must be alphanumeric characters or spaces
  - The password must be between 6 and 20 alphanumeric characters
  - The password must match the retype password field to successfully create an account

Integration Test
  - Confirm with Firebase that a new account was created
Manual Unit Test
  - Email Address
    - Try an invalid email address without the @ and/or domain extension, such as “myemail.”
    - Input valid email such as ”me@123.com.” Ensure the @ symbol and the domain extension is present. 
  - Nickname
    - Test a non-alphanumeric character
    - Input invalid nickname such as “|coolguy123!|”
    - Input a valid nickname such as "testing"
  - Password
    - Test less than 5 alphanumeric characters, such as “pass”
    - Test more than 20 alphanumeric characters
    - Have a non-alphanumeric character in a password between 6 and 20 alphanumeric characters 
    - Input a valid password such as “password1”

**Requirement:** Button to complete registration process that validates and verifies the information before submission

Integration Test
  - Clicking the register button will always update the firebase database with the new user
  - The button will redirect the user to the join/create group page when the registration is successful

UI/UX Test
  - Confirm that the button exists

Manual Unit Test
  - Clicking on the button will check the form inputs and will trigger an alert for the user of any forms that do not have valid input
  - Clicking on the button will log the user in when registration is successful
**Requirement:** User is presented with the option to create a group or join an existing group using a Group passcode

UI/UX Test
  - User is presented with a button to join an existing group
  - User is presented with a button to create a new group

Manual Unit Test
  - Clicking on the button to join an existing group leads to the join a group page
  - Clicking on the button to create a new group leads to the create a new group page

## Create a Group Feature
**Requirement:** User is able to create a new group
  - User is able to input a group name (does not need to be unique)
  - Group name must be alphanumeric characters or spaces
  - Group name must be at least 3-30 alphanumeric characters long and cannot start or end with a space

Manual Unit Test
  - Confirm that users are able to create new groups
  - Group name
    - Test a group name less than 3 alphanumeric or space characters
    - Test a group name more than 30 alphanumeric or space characters
    - Test a group name with non-alphanumeric or space characters
    - Test a group name that starts or ends with a space
    - Test a valid group name such as “Test group”
  - Creating a valid group updates the firebase database with the new group
**Requirement:** System must generate a unique Group Passcode for each group
  - The generated unique passcode will be 6 characters

Manual Unit Test
  - Generated passcode is unique among all other passcodes
  - Passcode is 6 characters long

**Requirement:** Group creator is able to send an email to invite others to this group
  - This email contains the generated Group passcode, group name, and a link to the login/register page
  - All invited email addresses must be a valid email address format

UI/UX Test
  - Sent email must contain the group passcode, group name, and a link to the login/register page

Manual Unit Test
  - Confirm that after creating a group, users are able to input email addresses to invite others to join that group
  - Email address
    - Try an invalid email address without the @ and/or domain extension, such as “myemail.”
    - Input valid email such as ”me@123.com.” Ensure the @ symbol and the domain extension is present. 

**Requirement:** Group creator is able to add new chores to their group (refer to add chores feature for more details)
  - Default set of chores can be added to the group’s initial chore list
  - Creator can opt out to not have default set of chores

Integration Test
  - All selected default chores are updated in the group’s chore list

Manual Unit Test
  - Group creator is able to select chores from a set of default chores
  - Group creator has the option to opt out of any default chores and start adding their own chores

UI/UX Test
  - After selecting chores or opting out, the user is redirected to the group settings page

## Join a Group Feature
**Requirement:** After completing registration, user is able to input a Group passcode which then adds their account to the group with a matching Group passcode

Integration Test
  - Users without groups should direct here
  - User should be directed to the Weekly Calendar page after joining a group

Manual Unit Test
  - Check Firebase to make sure user is set up
  - Check Firebase to make sure user is added to group

**Requirement:** If Group passcode does not match any existing Group passcode, user is prompted to try again

Manual Unit Test
  - System should be going through groups from Firebase to check for the correct group
  - User should not be seeing any behind the scenes information, only the error.