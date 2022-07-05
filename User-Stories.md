# User Stories

## Sign Up / Registration
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
 * When I'm on the /users/register page:
   * I would like to be able to enter my username, email, and preferred password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the sign-up form.
     * So that I can seamlessly access the site's functionality
   * After completion of the sign-up form, a few folders will be created and associated with my account. Then I would like to be redirected to the home page to start adding folders and activities
 * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
   * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /users/login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
    * So that I can seamlessly access the site's functionality
    * After completion of the log in form I would like to be redirected to the portfolio page.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Stories.
      * So that I can easily log out to keep my information secure.

## Create Folders
* When I create an account, several folders will be made for me.
  * I will be able to add folders to the new account.

## Viewing Folders
* As a logged in user, I want to be able to view folders that I have created on the side navigational bar.
  * When I'm on any page:
    * I can view all created folders in the side navigational bar.
    * I can see each name of the folder.
    * I want to be able to click on a specific folder and taken to the folder page with all associated activities with specific folder.
  * When I'm on the /folder/:id page:
    * I can view the name of folder and activities associated with that folder.
    * So that I can see what else I have to do in the specific folder.
    * I can also add, edit, or remove activities inside the folder.

## Updating Folders 
* As a logged in user, I want to be able to edit my folders by clicking an Edit button associated with the folder anywhere that folder appears.
  * When I'm on the home page:
    * When I click the "Edit" button an edit form will be shown
    * I can click "Confirm Edit" to make permanent changes to folders I have posted.
      * So that I can add or remove activities associated with that folder and change the name.

## Deleting Folders
* As a logged in user, I want to be able to delete my folders by clicking an Delete button associated with the folder anywhere that folder appears.
  * When I'm on the /folders or /folders/:id pages:
    * When I click the "Delete" button a modal confirmation will be shown
    * I can click "Confirm Delete" to permanently delete a folder I have posted along with any activities associated with folder.
      * So that when I realize there's no more use for that folder, I can delete it.

## Create Activity
* As a logged in user, I want to be able to create an activity.
  * When I'm on any page or a folder page:
    * I can create and submit a new activity depending on the folder or navigational add activity form. 

## Viewing Activities
* As a logged in user, I want to be able to view an activity that I have created.
  * When I'm on the /folder/:id page:
    * I can view all my activities associated with the folder.
    * I want to be able to view a specific activity and its contents.

## Updating Activity
* As a logged in user, I want to be able to edit an activity by clicking an Edit button associated with the an activity anywhere that an activity appears.
  * When I'm on the /today or /folders/:id pages:
    * When I click the "Edit" button a modal confirmation will be shown
    * I can click "Confirm Edit" to make permanent changes to an activity I have made.
      * So that I can add or remove an activity associated with that specific folder.

## Deleting Activity
* As a logged in user, I want to be able to delete my watchlists by clicking an Delete button associated with the watchlist anywhere that watchlist appears.
  * When I'm on the /folders or /folders/:id pages:
    * When I click the "Delete" button a modal confirmation will be shown
    * I can click "Confirm Delete" to permanently delete an activity I have posted.
      * So that when I realize there's nothing important to do in the folders, I can delete it.
