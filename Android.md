##User Interface
### **Android**
This contains methods used to render data to the user. Below is a documentation of the classes, method names, parameters and return types.

**MainActivity.java Class**

_NB:calls made inside methods are directed to: https://hidden-basin-54030.herokuapp.com/sdelab/control_

| Method Name   | return       | Parameters                  |Description    |
| ------------- |-------------- |-----------------------------|---------------|
|posst()        | void          |Json String array of user data|sends user data for saving|
|eddt()         | void          |Json String array of user data|sends user data to edit   |
|gett()         | void          | none           | called to get all registered users     |
|getHp()        | void          |person id       |called to get a person's health profile |
|gethp_hist()   | void          |person id       |called to get a person's health profile history|
|delPsn()       | void          |person id       |called to delete a registered user|
|resett()       | void          | none           |used to call the home page of the application|
|delHp()        | void          |h.profile id |called to delete a user's particular h.profile value|
|saveGoal()     | void          |Json String array of goal data|save a person's goal|
|getGoal()      | void          |person id       |used to retrieve the current running goal set|
|delGol()       | void          |goal id         |delete a person's goal|
|getMeasure()   | void          |  none          |gets all measure types registered|
|enpty()        | void          |  none          |response when a call returns no data|
|loadGift()     | void          |link to image, motivation string|display an image and motivation message to user|
|getAuthznCode()| void          |person id       |Get authentication code from runkeeper after logging in|
|getAccessToken()| void         |authentication code|Get access token from runkeeper|
|getTotalDistance()| void       |accessToken|retrieves a json array of total distance from Runkeeper|
|findTotalWalkingDistance()| void|json array of distance run|calculates the distance run, in kilometers|
|displayToast() | void          |message string|Toast to show messages in a short time popup|

**MyUtils.java class**

This has only one method

| Method Name   | return       | Parameters                  |Description    |
| ------------- |--------------|-----------------------------|---------------|
|sendurl()      | String       |target url, http method, data to send|used to make url calls to another service|
