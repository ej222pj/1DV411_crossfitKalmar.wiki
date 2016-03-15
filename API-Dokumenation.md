## API Documentation
---
### Methods

Request : /crosstag/v1.0/static_tagin_page  
Method : GET  
Params : None  
Return : render_template('static_tagin.html',
                           title='Static tagins')

Description : Renders a static page for the tagin view. Shows the person who tags in (This is polled from staticData.js)

---
Request : /crosstag/v1.0/get_events_from_user_by_tag_id/<tag_id>  
Method : GET  
Params : tag_id, STRING  
Return : {'value'} , OBJECT
Description : Gets all tags last month for specified user.

---

Request :/crosstag/v1.0/tagevent/<tag_id>  
Method : GET  
Params : tag_id, STRING  
Return : STRING
Description : Creates Tagevent, DetailedTagevent and increments the tagcounter in the User with the tagID and commits this to the database. The string returned is a concatenated string containing a timestamp and the tagged ID.

---

Request : /crosstag/v1.0/static_top_five 
Method : GET  
Params : tag_id, STRING  
Return : {'name', 'amount'} JSON-OBJ in numeric array 
Description : This function creates an array containing objects containing a name and amount of tags of the fetched Users. It returns it in JSON format.

---

Request : /crosstag/v1.0/last_tagin  
Method : GET  
Params : None  
Return : Tagevent in JSON format  
Description : This function fetches the last Tagevent from the database, creates an object and returns in JSON format.  


---

Request : /crosstag/v1.0/get_user_data_tag/<tag_id>  
Method : GET  
Params : tag_id string  
Return : User in JSON format  
Description : This function fetches a User with specified tag_id and returns it in a JSON format.  

---

Request : /all_tagevents  
Method : GET  
Params : None  
Return : HTML page containing array of Tagevents  
Description : Template engine renders an HTML page listing all Tagevents from newest to oldest. 
 
---

Request : /all_users/<filter>    
Method : GET  
Params : filter, STRING  
Return : HTML page containing array of Tagevents  
Description : Template engine renders an HTML page listing all Tagevents from newest to oldest filtered.  

---

Request : /crosstag/v1.0/get_user_data_tag_dict/<tag_id>  
Method : GET  
Params : tag_id, STRING  
Return : User, OBJECT  
Description : Returns a user based on tag_id, in form of a dictionary  

---  

Request : /last_tagins  
Method : GET  
Params : None  
Return : HTML page containing last 10 Tagevents.  
Description : Renders an html page listning the last tagevents stored in the db.  

---  

Request : /crosstag/v1.0/remove_user/<index>  
Method : POST 
Params : index INTEGER  
Return : Redirects to html page listing users.  
Description : Deletes the specified User locally (not on fortnox).  

---  

Request : /tagevent  
Method : GET  
Params : None  
Return : Returns html page listing Tagevents  
Description : Returns html page listing Tagevents  

---  

Request : /tagevent  
Method : GET  
Params : None  
Return : Returns html page listing Tagevents  
Description : Returns html page listing Tagevents  

---  

Request : /crosstag/v1.0/remove_user/<index>  
Method : POST 
Params : index INTEGER  
Return : Redirects to html page listing users.  
Description : Deletes the specified User locally (not on fortnox).  

---  

Request : /tagin_user
Method : POST/GET
Params : None
Return : Renders html page for with form for tagging in user (manually for testing) 
Description : Reads the form posted on tagin_user.html (if posted) and stores statistics in the normal way. This page is for manually testing tagging in.  

---  

Request : /search_user
Method : GET/POST
Params : None
Return : Renders html page with form to search for users.
Description : Renders html page, if form is posted it will also list Users by the filter you've searched for.

---  

Request : /crosstag/v1.0/remove_user/<index>  
Method : POST 
Params : index INTEGER  
Return : Redirects to html page listing users.  
Description : Deletes the specified User locally (not on fortnox).   


 
