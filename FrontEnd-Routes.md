## Splash Page
* A user that is not logged in will see the splash page.
  * `/`
  * Displays a sign-up/register button that will take them to the sign-up form to enter their username, email, hashed password, and balance.
  * Displays a log-in button that will take them to the log-in form to enter their credentials.
  * Displays the purpose and functionality of the web application.

## Log-in Page
* A user that is not logged in will see the log-in page.
  * `/login`
  * Displays a form where credentials can be entered.
  * Displays a log-in button that will check the entered credentials.
  * Displays a sign-up button that will take users to the sign-up page to create an account if they do not have an account.
  * Displays error if log-in attempt fails.

## Sign-up Page
* A user that is not logged in will see the sign-in page.
  * `/signup`
  * Displays a form where credentials can be entered.
  * Displays a sign-up button that will enter user's information to create an account.
  * Displays a log-in button that will take users to the log-in page.
  * Displays error or errors if sign-up attempt fails.

## Folders
* Get all of the Folders
  * `/today`
  * Displays all the folders with their names in the side navigational bar on the left.
  * Option to click on a folder name block and show the activities associated with that specific folder.
  * Option to click on a folder name block and hide the contents of the activities associated with the folder.

* Create a new Folder
  * `/folder`
  * Displays a button on dashboard to add a new folder to side navigational bar.

* Update a folder
  * `/folder/:id`
  * Displays an edit button with folder to let user edit title of folder in side navigational bar.

* Delete a folder
  * `/folder/:id`
  * Displays a button near folder for user to remove folder from his or her side navigational bar.

* Gets a specific folder
  * `/folder/:id`
  * Displays the name of a specific folder with all of the associated activities.
  * Displays the name of each activity as well as date of activity.
  * Displays an edit button associated with folder to add or remove activities from folder.
  * Displays a delete button associated with folder to delete folder and associated activities.
 
## Activities
* Get all of the user's activities
  * `/today`
  * Displays upcoming activities the user has by chronological order.
  * Option to click on a activity check mark and show the details associated with that specific activity.
  * Displays the name of each activity as well as date of activity.
  * Displays an edit button associated with activity to edit or remove activity.
  * Displays an add button to create a new activity. 