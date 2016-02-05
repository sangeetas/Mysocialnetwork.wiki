Welcome to the Mysocialnetwork wiki!

**Current status:**
­* A signup form with validation check for user input
* ­ A sign in form with validation check for user input
* ­ User's homepage: can post status, like/unlike them, post comments and like/unlike them ­ Go to another user's page by searching them by their name
* ­ Logout


**To do:**
In this code, every time a new comment/post is posted, the entire page reloads. I guess this can be avoided by using proper client ­ server data access architecture using AJAX, JSON and JS. In addition to this, there can be improvements in the following:
 ­
* better UI: Use Bootstrap
* separate html and php, better organisation of files
* Better storage of user information: storing the password in a more compact form(hex,
* binary)
* Don't load all the posts at once. Only a certain number and a button to load more option to Delete/edit posts
* create DB tables using PDO
* use a config file to access database credentials