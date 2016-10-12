## Use Case Document
## For User Stories 01.01.01 - 01.08.01

### 01.02.01
Use Case Name: SeeCurrentRideRequests

Participating Users: Rider

Goal: Rider views the ride requests they have made in the past and are currently open.

Trigger: Rider selects their 'Rider' section.

Precondition: Rider needs have previously created ride requests.

Postcondition: Rider is able to see the ride request items associated with themselves.

Basic Flow:

1. System presents a user their home page on which one of the options is to interact with the app as a 'Rider'.

2. The user selects this 'Rider' option.

3. The system presents the current list of open ride request items associated with this Rider profile. Closed requests and completed requests are not displayed here.

4. The colour of each ride request item designates the planning stage it is at. (green means good to go, yellow means rider needs to select a suitable driver from those that accepted the request)

Exceptions:

3. If the Rider has not previously made any ride requests

- Display a empty list with overlay text saying 'no ride request yet made'

Qualities: System presents ride requests list in under a second after being selected.

Constraints: NIL

Includes: Rider must have logged into system.

Related Artifacts: NIL

Notes: NIL

Open Issues: Yet to be implemented. 