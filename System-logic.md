**Controller service**
This service receives calls from the User interface android application and its where data manipulation takes place. User data is sorted here before it is sent to the next service. This service 

Methods

| Name          | Atns   |Path| Parameters| returns       |Description    |
| ------------- |-------------- |-----|-----------|---------------|---------------|
|   addUser     |   POST        |/user|Json String array of user data|Json String array|Adding a new person and health profile|
|   editUser    |   PUT         |/user|Json String array of user data|Json String array|Edit a person and his health profile|
| getPersonhp   |   GET         |/user_hp/{pid}|person id|Json String array|Get h.profile of a given person|
|getPersonhp_hist| GET          |/hp_hist/{pid}|person id|Json String array|Get person's h.profile history|
|getPeople| GET  |/user_all|   none        |Json String array|Get a list of all users|
|delpsn|DELETE|/{id}|person id|Json String array|Delete a particular user|
|delhp   |DELETE|/hp/{id}|h.profile id|Json String array|Delete a particular health profile|
|addgoal|POST|/goal  |Json String array of user goal|Json String array|Save a person's goal|
|getMeasure|GET|/measure|    none |Json String array|Get measure types saved|
|getPersonGol|GET|/goal/{pid}|person id|Json String array|Get a person's goals|
|distance|GET|/miles/{mls}|data from runkeeper|image path and message|Calculates distance left to achieve goal and motivates user|
|delPersonGol |DELETE|/goal/{gid}|goal id|Json String array|Delete a particular goal|
| randInt |  none    | none    |two integers(min, max)| integer|Get a random number withing a range but include range values|
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |
|               |               |             |               |               |