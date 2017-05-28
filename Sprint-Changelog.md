# Changelog
## 5.28.17
- _Bug Fix_: Teacher is brought back to class details page after creating an activity

## Sprint 13
### For Users:
- Teachers can create activities for students to do for their classes
- _Bug Fix_: Teachers cannot join their own classes as a student
- _Bug Fix_: Variables are only on the left side of the equation
- _Bug Fix_: **Remove Student** link has hand cursor instead of pointer
- _Bug Fix_: **Remove Student** link shortened to an X to handle longer emails in panel
- _Bug Fix_: User now must join a class before being able to see activities
- UX improvements and language changes when solving a problem
- 4 realistic bad step types: drop terms, wrong answer at end, swapping numbers and operators

### For Developers:
- Project README update

***

## Sprint 12
### For Users:
- System selects a problem template based on a user's history
- Join a class by access code
- Edit class details button added to teacher dashboard
- Edit class details button moved to teacher panel when viewing class details
- Substeps when solving problems are selectively shown to be more like an actual user
- Page scrolls to bottom after each step
- Problem bad step limit set to 1

### For Developers:

***

## Sprint 11
### For Users:
- Teacher can remove students from a class and student is notified of their removal
- Student can identify and correct problem steps
- User can reset their password from signin page
- Student can get to problems from within a class
- Problems can be generated from a template
- Class access code is displayed for teachers
- Teacher can edit class details
- Problem bad step limit and color configuration for user testing

### For Developers:
- Enable production mode on staging
- Code coverage reports now generated when running tests

***

## Sprint 10
### For Users:
- Admin can create books in the system
### For Developers:
- Group access to staging database on AWS
- Books table added to LocalDB and BuildScript

***

## Sprint 9
### For Users:
- Ability to go back to class details page after completing a problem
### For Developers:
- Python decorator added to handle OPTIONS requests

***

## Sprint 8
### For Users:
- App version, MIT license, and link to repo is displayed in footer
- "* Required" added to all required form fields
- Display of problem and steps
- "Failed to load classes" toast is removed when loading app with expired auth token
- HTML email sent to users after registration with activation link reflecting environment from which it was sent.
- Activation page for users to go to after clicking activation link

### For Developers:
- Class list component made to display list of classes for different users
- Deployment does not delete logs
- Refactor getUserByEmail() to have single return

***

## Sprint 7
### For Users:
- Users will see a new error when registering for an account that will not disclose if the email is already in the system
- The cursor when hovering over the logout link has been updated for better usability
- Users will see a new error when logging into mentii when authentication fails due to bad username/password combo
- User will be able to see details on classes
- Teachers will be able to see a list of students in their class

### For Developers:
- Logging has been improved for authentication
- New staging and prod environments have been created to be identical and running python 2.7
- Build script has been modified to handle building to prod and staging
- Build script has been modified to track versions better and will show version when building in slack and on the tarball
- `version` command has been added to the servers to quickly determine the deployed version of the app
- Design document was created
- Mathsteps has been integrated
- Codeclimate has been integrated to help improve code quality
- Wiki pages were created for manual testing and pull request processes


***

## Sprint 6
### For Users:
- Allowed teachers to view classes that they are teaching
- Gave students the ability to join a public class
- Gave teachers and admins the ability to create a class
- Gave admin the ability to change user privileges
- Clear placeholder text on clicks

### For Developers:
- Dependencies are now locked
- We have decided on mathsteps for problem handling
- Created a tool to scrape the project board on github to keep track of agile metrics


***

## Sprint 5
### For Users:
- User can see list of public classes to join
- User can see list of classes they are members of
- User can log out of the system

### For Developers:
- PhantomJS for Karma testing
- Utility file for interfacing with DynamoDB
- Auto population of data into local DB for faster functional testing


***

## Sprint 4
### For Users:
- System feedback to user when Frontend is loading or waiting
- System displays a notification of errors applicable to users (e.g. Unable to sign in with credentials)

### For Developers:
- DB is cleaned on build and deploy
- Logging for debugging of system


***

## Sprint 3
### For Users:
- User can sign in with registered credentials

### For Developers:
- DB utils
- Standard JSON response format established
- Abstraction of API calls with Angular Services


***

## Sprint 2
### For Users:
- User can register for an account
- User is sent activation link in email

### For Developers:
- None


***

## Sprint 1
### For Users:
- None

### For Developers:
- Git tutorial for developers
- Establishment of development workflow in git
- Setup of AWS environment
- Auto build and deploy scripts for continuous integration on Tux and Twinkle