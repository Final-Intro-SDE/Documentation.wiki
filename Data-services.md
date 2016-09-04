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

This includes external data sources which have data used in the application. Specifically two sources are used ie RUnkeeper and Flickr
A link to the Flickr data source is; https://api.flickr.com/services/rest/?method=flickr.people.getPhotos&user_id=144072969@N04

It returns the xml below

`<rsp stat="ok">
<photos page="1" pages="1" perpage="100" total="10"><photo id="29286191546" owner="144072969@N04" secret="e416446571" server="8716" farm="9" title="sweatz" ispublic="1" isfriend="0" isfamily="0"/>
<photo id="29241289811" owner="144072969@N04" secret="9877a3e0f7" server="8549" farm="9" title="sweat9" ispublic="1" isfriend="0" isfamily="0"/><photo id="29241289191" owner="144072969@N04" secret="a53f81998b" server="8478" farm="9" title="sweat8" ispublic="1" isfriend="0" isfamily="0"/>
<photo id="29286191706" owner="144072969@N04" secret="8c326b13a9" server="8031" farm="9" title="sweat7" ispublic="1" isfriend="0" isfamily="0"/><photo id="29286192336" owner="144072969@N04" secret="e16f8c33c0" server="8484" farm="9" title="sweat6" ispublic="1" isfriend="0" isfamily="0"/>
<photo id="29245442135" owner="144072969@N04" secret="6b2ca0c413" server="8085" farm="9" title="sweat5" ispublic="1" isfriend="0" isfamily="0"/>
<photo id="29245442255" owner="144072969@N04" secret="56524ea7d9" server="8484" farm="9" title="sweat4" ispublic="1" isfriend="0" isfamily="0"/>
<photo id="29245442355" owner="144072969@N04" secret="73e2edf814" server="8084" farm="9" title="sweat3" ispublic="1" isfriend="0" isfamily="0"/>
<photo id="29245442465" owner="144072969@N04" secret="41aac63911" server="8045" farm="9" title="sweat2" ispublic="1" isfriend="0" isfamily="0"/>
<photo id="28624712173" owner="144072969@N04" secret="0e58a74aac" server="8486" farm="9" title="sweat1" ispublic="1" isfriend="0" isfamily="0"/>
</photos>
</rsp>`

For Runkeeper, there is no direct link since it requires a user to login.


