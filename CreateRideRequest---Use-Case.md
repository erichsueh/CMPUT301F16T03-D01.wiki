## Use Case Document
## For User Stories 01.01.01 - 01.08.01

### 01.01.01
Use Case Name: CreateRideRequest

Participating Users: Rider

Goal: Rider creates a ride request for themselves

Trigger: Rider selects 'create a new ride request'.

Precondition: Rider needs to know what they would like to call their ride, where they would like to be picked up, where they 
are going, how many individuals the rider is for, and when they would like to get this ride.

Postcondition: Rider is able to then see the ride request item associated with themselves with the start location and end location.

Basic Flow:

1. System prompts Rider to enter name of ride, start location, end location, when the ride is for, and how many people it is for.

2. Based on the above information the system proposes a cost the rider can edit.

3. The rider confirms they would like this request saved.

4. The system saves this 'ride' and stores it in the rider's ride request list.

5. The system displays this ride request list to the rider with the new addition as evidence of the event.

Exceptions:

1. If Locations entered are not recognized locations

- Display error
- Prompt rider for new location

1. Time entered is not valid

- Display error
- Prompt rider for valid time

1. If number of people entered is not an integer

- Set field to 1
- Continue

Qualities: System saves ride and presents saved information in list format in under 2 seconds.

Constraints: Locations must be accessible by car.

Includes: Rider must have logged into system.

Related Artifacts: NIL

Notes: NIL

Open Issues: Yet to be implemented. 
