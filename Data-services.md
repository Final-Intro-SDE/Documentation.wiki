### Client service
This service is called by the controller service. It involves two API's, ie REST for receiving requests and SOAP for communicating with the server service. 

**PersonCollectionResource.java class**
**Methods**

| Name          | Atns   |Path| Parameters| returns       |Description    |
| ------------- |-------------- |-----|-----------|---------------|---------------|
|getPersonsBrowser()|GET|none|none|json string array of users|Return the list of users|
|createPerson()|POST|none|person object|person object|Save new person |
|newPerson()|PUT|/user|person object|person object|Edit person|
|delPerson()|DELETE|/{personId}|person id|List of users|Delete a user|
|delHP()|DELETE|/hp/{hid}|h.profile id|List of users|Delete a health profile|
|getPerson|GET|/{personId}|person id|json array of h.profile|Get a person's health details|
|getPersonhp_hist|GET|/hp_hist/{pid}|person id|json array of h.profile|Get a person's health history|
|addHP|POST| /hp|h.profile object|list of person's h.profiles|Save a user's health profile|
|updateMeasureid|PUT|/hp|h.profile object|list of person's h.profiles|Update a user's health profile|
|addGoal|POST|/gol|goal object|json array of goals|Save a goal|
|addType|POST|/typ|type object|json array of type|Save a type|
|getType|GET|/typ|none|json array of type|Get measure types|
|updateGoal|PUT|/gol|goal object|goal object|Edit a goal|
|delGl|DELETE|/gol/{gid}|goal id|List of all people|Delete a particular goal|