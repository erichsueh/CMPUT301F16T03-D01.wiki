## Use Case Document
## For User Stories 01.01.01 - 01.08.01

### 01.03.01
Use Case Name: ViewRideRequestAcceptances

Participating Users: Both Users (Rider and Driver)

Goal: To get feedback from other app users as soon as someone has accepted my ride request

Trigger: Rider selects 'create a new ride request'.

Precondition: One or more drivers need to have accepted the ride request made by this rider.

Postcondition: Rider is reassured with the knowledge that someone is willing and available to drive them where they need to go.

Basic Flow:

1. A driver on the system sees the ride request made by this rider.

2. This driver decides they would like to fill the request made by this rider and then indicates as much

3. The system then saves the driver's profile to the ride request item in a list of drivers who have accepted the request

4. As soon as the list of drivers who have accepted for a ride request is 1 or greater, the 'status' of the request is changed from 0 to 1 indicating a transition to the next stage of ride planning.

5. A status change to a ride request item also causes it to change colour thus making the rider who made the request immediately aware of the development. (This colour change could be from colourless to yellow for example)

Exceptions: NIL

Qualities: System propagates the ride request status change globally in under a minute.

Constraints: The Rider must be online to view/get this notification.

Includes: Rider must have logged into system. There must be at least 1 driver registered on the system.

Extends: CreateRideRequest, SeeCurrentRideRequests

Related Artifacts: NIL

Notes: NIL

Open Issues: Yet to be implemented.