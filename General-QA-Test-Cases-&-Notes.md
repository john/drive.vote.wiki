The following outlines testing for the Drive The Vote (DtV).

# Quick Things To Do For testing

Testing should ensure that create, reload, update, and delete (CRUD) functionality works.

## Schedule a ride
To test signing up for a ride:

1. Voter - unique (cell) number and email address
2. Admin, Super Admin, or Dispatch - an account to access the ride zone's dispatch mode.

### Form
After creating a ride zone, use the schedule like to sign up. Should be similar to: 
https://dev.drive.vote/ride/[ride zone slug]

* Test sending the following message from the voter/ride account:
 * no name; name more than 50 characters; less than 50 characters
 * no address; valid address; invalid address
 * no city; valid city; invalid city
 * no phone number; valid phone number - e.g. (555) 555-5555, 555-555-5555, 5555555555; invalid phone number
 * no email address; valid email address, duplicate email address; invalid email address
* Verify each of the following:
 * On successful scheduling, the user is taken to a landing page that will show their information
 * On successful scheduling, the user would receive text message informing them ride is scheduled
 * On successful scheduling, the user information would be correct in the dispatch dashboard
 * On failure, there would be an informative error message helping the user make changes so they could successfully create a ride.

Testing should be performed in English and Español.


## Bot & Voter/Rider Communication

To test bot and voter communication the following accounts will be required:

1. Voter - unique (cell) number and email address
2. Driver - unique (cell) number and email address
3. Admin, Super Admin, or Dispatch - an account to access the ride zone's dispatch mode.


### Scheduling
When a voter signs up for a ride the bot will send a text and email to voter. 

If the address field for the voter is let blank or malformed at the time of scheduling a ride it will set the bot down a different path. These scenarios should be tested.

**Scheduling a ride**
* Verify each of the following:
 * Upon scheduling a ride the voter should get a text message informing them they are signed up


### Reminder of ride

Fifteen (15) minutes before a pick the bot will text the driver/voter. The following interactions should be check:

**Confirmation**
* Test sending the following message from the voter/ride account:
 * "1"
 * "Confirm"
* Verify each of the following:
 * Upon confirmation the voter/rider should get a text message informing them the a driver will be assigned 
 * The dispatch app conversation will track the response from the voter/app
 * The dispatch app will be in Talking tab informing them a driver should be assigned

**Reschedule**
* Test sending the following message from the voter/ride account:
 * "2"
 * "Reschedule"
* Verify each of the following:
 * Upon sending request to reschedule the voter/rider should get a text message informing them how to change pick up time 
 * The dispatch app conversation will track the response from the voter/app
 * The dispatch app will have an alert informing them a driver may not be needed and the pick up time may change

**Cancel**
* Test sending the following message from the voter/ride account:
 * "3"
 * "Cancel"
* Verify each of the following:
  * Upon sending request to cancel the voter/rider should get a text message informing them the ride is canceled
  * The dispatch app conversation will track the response from the voter/app
  * The dispatch app will remove the voter/rider the "Need Driver" tab to the the "Inactive" tab

**Speak to someone**
* Test sending the following message from the voter/ride account:
 * "4"
 * "Speak"
* Verify each of the following:
  * Upon sending request to speak to someone the voter/rider should get a text message informing them the voter/rider would like to speak to someone
  * The dispatch app conversation will track the response from the voter/app
  * The dispatch app will leave the voter/driver in the "Need Driver" tab

Out of bounds testing should be performed testing scenarios including:
* Voter/rider texting when bot not expecting communication - e.g. like a random "hi"
* Texting after a cancelled ride
* cancelling multiple times
* and other beneficial texts that may impact bot performance and functionality
* testing should also be done in spanish

If you are experiencing issues and not receiving text messages, you may have been blacklisted. From your voter cell message "START" to the ride zone number. 


## Roles
Create multiple users accounts one for each role. A user can only be granted the Super Admin role by another Super Admin (so track down an existing Super Admin to help you get you account going).

**Dispatcher Role** 
* Verify each of the following:
 * Upon logging in user is redirected to dispatcher
 * Able to open a conversation
 * Able to send a text to a voter
 * Able to update voter information in conversation
 * Able to schedule a new ride

**Zone Admin Role** 
* Verify each of the following:
 * Upon logging in user is redirected to Zone Admin area
 * Able to open Dispatcher
  * Able to open a conversation
  * Able to send a text to a voter
  * Able to update voter information in conversation
 * Able to schedule a new ride
 * Able to view the ride zone in "admin"
  * Able to edit ride zone and save
  * Able to Add a new driver
  * Able to Remove an existing driver
  * Able to Add a new dispatcher
  * Able to Remove an existing dispatcher
  * Able to Add a new zone admin
  * Able to Remove an existing zone admin


## Drive the Vote sign up
Each "Volunteer to for [city]" should be tested to ensure they work. Links are similar to https://dev.drive.vote/volunteer/[ride zone slug] - e.g. https://dev.drive.vote/volunteer/dayton

* Test sending the following message from the driver account:
 * no name; name more than 50 characters; less than 50 characters
 * no address; valid address; invalid address
 * no city; valid city; invalid city
 * no phone number; valid phone number - e.g. (555) 555-5555, 555-555-5555, 5555555555; invalid phone number
 * no email address; valid email address, duplicate email address; invalid email address
 * no car; valid car; invalid car
 * no password; valid password; invalid password
* Verify each of the following:
 * On successful scheduling, the user is taken to a landing page that will show their information and says thank you
 * On successful scheduling, the user would receive text message informing them to confirm their cell number
 * On successful scheduling, the user information would be in the Admin > Drivers.
 * On failure, there would be an informative error message helping the user make changes so they could successfully create a ride.

Testing should be performed in English and Español.

### Driving app
Once a driver is sign up, log into Admin > Drivers and make the driver available. Next go add the ride zone and add the driver to that zone.

Once driver in the ride, log into the site as the driver and ensure you can enable geolocation and start driving.