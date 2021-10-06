# High-Level Context Diagram

![Context Diagram](<https://github.com/gcivil-nyu-org/Team_Team3_CS-GY-6063-Fall2021/blob/develop/Team%203%20Context%20Diagram%20w_%20Epics%20(Updated).jpg>)

# User Personas

## User:

The users in our application are individuals interested in connecting with others to participate in outdoor activities/sports. Users can register for an account and create a profile with their activity interests, experience level, and location. Users can create and/or join events depending on their interests. Users can also message their Outdoor Squad (other users they have interacted with for events in the application) to further engage with the platform and community.

## Admin:

The administrator(s) are the developers (i.e. Team 3). For now, they do not require a front end user interface in the application. Administrators review the behavior of reported users to determine if they should be removed from the application. They also make sure the parks database is up to date (updates are rare).

## Data Sources:

The application includes a listing of all NYC facilities where the user can create an event. This data is pulled from the NYC Department of Parks and Recreation. The database also includes data generated within the application by users: all events and user profiles.

# Epics

## User: Account Registration & Management

Users can register for our application by providing an email address and password. They can use this information to log into the application. If desired, they can change their email address and password. If they forget their password, they have the option to reset their password.

* As a user, I want to create an account by providing a first and last name, email, and password, so I can start using the application.
* As a user, I want to log into my account using my correct email and password so that I can interact with the application. 
* As a user, I want to see an error message if I enter an incorrect email-password combination, and be able to attempt logging in again.
* As a user, I want to be able to reset my password so that I can log back in if I forget it.

## User: User Profile

Users can create a profile with their name, activity interests, experience level, and location. They can make updates to the information in their profile, as necessary. Users can also delete their profiles.

## User: Message Other Users

Users can message their Outdoor Squad to chat, hang out with each other, etc.

## User: Create an Event

Users can determine the activities/facilities available in their desired locations, and create an event by filling out an event details form. They will receive confirmation their squad has been formed. If necessary for their event, the application will direct users to the NYC parks website to make a reservation.

## User: Join an Event

Users can discover what events are available based on their interests, time, and location preferences. They can become part of the squad of event participants and receive confirmation of the event(s) they are attending.

## User: Event Cancellation

Users can cancel attendance up to 2 hours before an event, whether they created or joined the event. If there is a cancellation, users with location and activity preferences that match the event are notified that a spot has opened up in the event squad. Users receive confirmation that the application has pinged other users to fill up the available spots, and if the event then fills up, receive confirmation that their squad has re-formed.

## User: Report No-shows

Users can report other users for not showing up to an event without first cancelling.

## User: Report Inappropriate Behavior

Users can report other users for inappropriate and/or harmful behavior within the scope of the application (messaging, while participating in events, etc.).

## Admin: Manage Reported Users

Administrators will have the ability to review inappropriate behavior reported by users, as well as remove flagged users from the application as necessary.

## Data Sources: List Outdoor Recreation Locations

We will use NYC Open Data to provide a list of NYC outdoor recreation areas and facilities.

## Data Sources: List User and Event Information

Users will be able to see relevant information about nearby events of interest, the events they are attending, and other users in their Outdoor Squad. This data comes from information users have inputted within the application, and lives in the database "behind" the application.

# Activity Diagrams

## User: Account Registration & Management

![Account Registration and Management Activity Diagram](./assets/images/Account-Registration-And-Management-Activity-Diagram.jpg)
