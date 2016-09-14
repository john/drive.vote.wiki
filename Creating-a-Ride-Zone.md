## Commitment from local users
Before creating a ride zone we need a firm commitment from a field office or other local entity to work with us to make it a success. They need a single point person to lead the project on their end, to finding a dispatcher and volunteers drivers, and to make sure their people are familiar with the system. We commit to doing everything we can to help, and to make it as easy as possible.

## Get a phone number from Twilio
Complete documentation [here}(https://github.com/john/drive.vote/wiki/Buying-and-Configuring-Twilio-Numbers), but in brief, you can search for local area codes [here](http://www.allareacodes.com/area-code-lookup/) (confirm with the local admin that the selected area code is appropriate). Once you know the area code you can search Twilio for number in it [here](https://www.twilio.com/console/phone-numbers/search). Make sure the number you select has SMS, MMS, and voice capability. Once you've gotten the number and are setting it up, make sure that in the 'messaging' section 'A message comes in' is configured with a webhook pointing to 'https://drive.vote/api/1/twilio/sms,' as an HTTP POST

## Create the DtV account
A DtV administrator can create a ride zone [here](https://drive.vote/admin/ride_zones). The RZ name will appear on the top of their dispatch page, the slug should be all lowercase with no spaces--it's used in the URL, ie, /dispatch/toledo_oh. Be sure to add the name and info for the ride zone administrator at the local level, so that in addition to creating the ride zone, a user account is created for them.

## Add dispatchers and drivers (wip)
- Each ride zone has a dispatch page
- Each dispatch page has a link to a page where volunteer drivers can sign up for that specific ride zone
- Each dispatch page has a link to a page where voters can schedule rides for that RZ
- Still need an admin page just for RZ admins, only show them their own options
- Document promoting unassigned drivers to full drivers
- Document making someone a dispatcher (editing the RZ, though maybe it needs its own page)
