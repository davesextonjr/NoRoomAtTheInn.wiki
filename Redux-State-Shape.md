Redux Slices of State:
* session
* spots
* singleSpot
* reviews

Session manages the state of the current user - handling logging in and logging out.

Spots manages the loading of all spots as well as the adding, deleting, and editing of a specific spot.

singleSpot manages the Spot currently being displayed and interacted with. The single spot has access to additional details like the Owner's details.

Reviews is responsible for creating, reading, updating, and deleting the reviews connected to the single spot.

