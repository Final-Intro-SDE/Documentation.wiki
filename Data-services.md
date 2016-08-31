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
|getPerson|GET|/{personId}|person id|person object|Get a person using their id|
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |