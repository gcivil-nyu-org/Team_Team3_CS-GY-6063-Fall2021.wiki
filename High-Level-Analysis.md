# High-Level Context Diagram

![context diagram](Context-Diagram.jpg "Context Diagram")

# User Personas

## User:

The users in our application are individuals interested in connecting with others to participate in outdoor activities/sports. Users can register for an account and create a profile with their activity interests, experience level, and location. Users can create and/or join events depending on their interests. Users can also message their Outdoor Squad (other users they have interacted with for events in the application) to further engage with the platform and community. 

## Admin:

The administrator(s) are the developers (i.e. Team 3). For now, they do not require a front end. The administrator makes sure the parks database is up to date (updates are rare) and reviews reported users to determine if they should be removed from the application. 

## Database:

The database includes a list of all available NYC facilities where the user can create an event. This data is pulled from the NYC Department of Parks and Recreation. The database also includes data generated within the application: all events and user profiles. 

# Epics

## User: User Registration & Management 

Users can register for our application by providing an email address and password. They can use this information to log into the application. They can change their email address and password, as necessary. 

## User: Create Profile 

Users can create a profile with their name, activity interests, experience level, and location. They can make updates to information in their profile as necessary. 

## User: Create an event

- As a user, I want to browse the map to discover what activities are available in my location of interest
- As a user, I want to filter facilities based on my outdoor/sports interests to make a choice
- As a user, I want to create an event by filling out the event details form
- As a user, I want to receive confirmation that my squad has been formed so I can play a game
- As a user, I want to be able to be directed to the NYC Parks websites to make reservations once my squad is formed

## User: Join an event

## User: Cancel from an event

## User: Report no-shows

## User: Report inappropriate behavior

## User: Connect with Outdoor Squad

## Admin: Manage reported users

## Database: List Outdoor Recreation Locations 
We use NYC open data to populate our database with outdoor recreation areas. 

## Database: User and Event Information
The database will also be populated with user and event information generated from the application.
