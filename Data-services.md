###Database

**Tables**

**Person**---------------------------------------------------------**Type**

| Column   | Data type |size| Key  |     | Column   | Data type|size       | Key  |
| -------- | --------- | ------ |------|-----| -------- |---------|------- |------|
|pid|integer|-|primary||tid|integer|-|primary|
|firstname|varchar|50|-||type|varchar|20|-|
|lastname|varchar|50|-||measure|varchar|50|-|
|birthdate|varchar|20|-||


**Healthprofile**----------------------------------------------------**Goal**

| Column   | Data type |size| Key  |     | Column   | Data type   |size | Key  |
| -------- | --------- | ------ |------|-----| -------- |---------| ------- |------|
|hid|integer|-|primary||gid|integer|-|primary|
|value|text|-|||goal|text|-|-||||
|datecreated|text|-|||tid|integer|11|Foreign|
|tid|integer|11|Foreign||pid|integer|11|Foreign|
|pid|integer|11|Foreign|


**Domain classes**

In our domain, we have four classes which correspond to the four tables used in our database ie Person, Type, Healthprofile and Goal. The classes correspond to the table names eg _Person.java_ and the methods involved are the _setter_ and _getter_ methods used in data persistence


### Client service
This service is called by the controller service. It involves two API's, ie REST for receiving requests and SOAP for communicating with the server service. The link to this service is; https://powerful-refuge-96497.herokuapp.com/sdelab/person 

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

###Server service
This service is responsible for handling all data related requests ie persistence and retrieval related tasks. It talks to the database adaptor. It also contains methods which are used in the persistence and retrieval of data at the database level. It was built basing on SOAP. The link is; https://damp-mesa-63325.herokuapp.com/ws/people?wsdl

**Methods**

| Method Name   | return        | Parameters  | Description    |
| ------------- |-------------- |-------------|---------------|
|getPersonById|person object|person id|return a person by id|
|getAll|List of person object|  none|Get all person's in the database|
|savePerson |person object|person object|save a person|
|updatePerson|person object|person object|update a person|
|removePerson|List of person object|person id|delete a person|
|getHProfByPrsnMeasure|List of h.profile objects|person id, measure type|get a person's h.profile value|
|getHealthprofByPid|List of h.profile objects|person id|get a person's h.profile|
|getHealthProfByPidTid|h.profile object|person id, type id |get a person's h.profile value using type|
|getHealthById|h.profile object|h.profile id|return a healthprofile by its id|
|saveHealthprofile|h.profile object|h.profile object|save a user's h.profile|
|updateHealth|h.profile object|h.profile object|update a user's h.profile|
|removeHealth|h.profile object|h.profile id|delete a health profile|
| getAllType|List of measure type objects|none|retrieve all the measure types|
|getTypeById|Type object|Type id|Get a type by its id|
|getTypeByString|Type object|Type tag|Get a type by the word describing it|
|saveType|Type object|Type object|Save a Type object|
|updateType|Type object|Type object|Update a Type object|
|removeType|Type object|Type object|Delete a Type object|
|getAllGoal|List of Goal object|none|Get a list of goals|
|saveGoal|Goal object|Goal object|save a goal|
|getGoalById|Goal object|Goal object|Get a goal by its id|
|updateGoal|Goal object|Goal object|Update a goal|
|deleteGoal|List of Goal object|goal id|Delete a goal|
|getGoalByPid|List of Goal object|pesron id|return a list of a user's goals|
|getAllHealth|List of h.profile object|none|Get a list of h.profiles|

**Adaptor services**

This includes external data sources which have data used in the application. 

**Runkeeper**

This service is used to retrieve information about the distance covered when a user runs. This is recorded using the runkeeper application and access to this data is made possible by the runkeeperapi. The link to the service is; https://quiet-taiga-62056.herokuapp.com/sdelab/runkip/authc/

**Methods**

| Method Name   | return        | Parameters  | Description    |
| ------------- |-------------- |-------------|---------------|
|getAccessToken2| None |authentication Code| calls a method which converts the code to acceptable parameter|
|getAccessToken|None| authentication Code|Return an access token to runkeeperapi|
|getTotalDistance |None|access token|get distance covered by a user of runkeeper|
|findTotalWalkingDistance|distance covered|json array of distance from above method|Get total kistance covered in kilometers|

**Flickr service**

This service is used to get images (rewards) from flickr. The link to the service is; https://hidden-savannah-56220.herokuapp.com/sdelab/flicka/miles/

**Methods**

| Method Name   | return        | Parameters  | Description    |
| ------------- |-------------- |-------------|---------------|
|distance|image from flickr|distance covered and user's Id|calculates difference between distance covered and set goal, calls method to get motivation images|
|getImage|motivation image from flickr|  id of the image|called by above method to access flickr|


