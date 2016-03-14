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

