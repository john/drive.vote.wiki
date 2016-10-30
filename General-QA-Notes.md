The following outlines testing for the Drive The Vote (DtV).

Testing should ensure that create, reload, update, and delete (CRUD) functionality works.

## Git Labels
There are two (2) labels for tracking QA testing:
* QA required
 * This label informs the developers and QA engineers that test should be performed after an issue is resolved. The steps to verify an issue should be included in the Expected Results.
* QA verified
 * Typically a bug that is already closed and fixes in place. This label is used once a issue is verified using the Expected Results. 

If an issue is closed with the "QA required" label but is still reproducible or does not meet all the expected results, the issue should be reopened and the label left at " QA required"; add a comment explaining what was tested and the current actual results.

The following query will show issues that are closed that need to be tested:
* is:issue is:closed label:"QA required" 


# General information
## Scope of Sites
* Drive to Vote (Development)
 * https://dev.drive.vote
 * This is the test site. All testing should be done on this site.
* Drive to Vote (Production)
 * https://www.drive.vote
 * This is production site; at this time no testing should be performed on this site. Only spot checks can be performed by express permission from John McGrath.
* Drive to Vote - Information
 * https://info.drive.vote
 * This site contains information about dev.drive.vote. The should be no testing performed on this site.

## Roles

Roles include:
* Unauthenticated user - this is a casual browser that is no logged in
* Driver - Authenticated user that is a driver
* Dispatcher - Authenticated user that is coordinating a ride zone
* Admin - Authenticated user that is managing ride zones
* Super Admin - Authenticated user that is able to control various aspects of DtV and its data
* Voter - Authenticated user that is looking for a free ride

## Quick Things To Do For testing
### Bot & Voter/Rider Communication
Fifteen (15) minutes before a pick the bot will text the driver/voter. The following interactions should be check:
1. Confirmation or each response:
 * "1"
 * "Confirm"
 * Verify:
  * Upon confirmation the voter/rider should get a text message informing them the a driver will be assigned 
  * The dispatch app conversation will track the response from the voter/app
  * The dispatch app will have an alert informing them a driver should be assigned
2. Reschedule:

### Roles
Create multiple users accounts one for each role. A user can only be granted the Super Admin role by another Super Admin (so track down an existing Super Admin to help you get you account going).

## X-Code and Simulator
The following link may be beneficial: http://www.macinstruct.com/node/494

Depending on what version of X-Code you are using Simulator may have moved from [package contents] > Applications to [package contents] > Developer > Applications
* Las Vegas, NV
 * 36.1699 / -115.1398 (36.1699° N, 115.1398° W)
* Florida 5th cd
 * 28.5383 / -81.3792 ( 28.5383° N, 81.3792° W)


## API
* https://dev.drive.vote/api/1/ride_zones/[#]/conversations
* https://dev.drive.vote/api/1/ride_zones/[#]/drivers