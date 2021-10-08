# User Stories

## User

### Sign up
* As an unregistered user I want be able to create an account in order to rent other cars and lease out my cars
    * When I'm on the **signup page**
        * I want to enter my username, email address and password in order to create an account.
            * When I signed up successfully
                * I want the website to log me in
            * When I sign up unsuccessfully
                * I want the website to display the sign up errors so I can try again.
                * I want to website to retain OK data so I do not have to re-enter it (except password)

### Log In
* As an unauthenticated user I want to be able to log into my account so I can create and have access to cars available to rent
    * When I'm on the login page
        * I want to enter my email address and password or my username and password in order to log in.
            * When I log in successfully
                * I want the website to redirect me to the **home page**.
                * I want the website's sign up and log in page to be unavailable.
                * I want the website to persist my log in session until I log out or after 2 days since last log in.
            * When I log in unsuccessfully
                * I want the website to display the sign up errors so I can try again.
                * I want the website to display a cleared log in form.

### Demo User
* As an unauthenticated and unregistered user I want to be able to visit the site as a guest with full functionality
    * When I click the 'Demo User' login button
        * I want the website to redirect me to the **home page**.
        * I want the website's sign up page to still be available.
    * As a demo user, when I click the log out button
        * I want the website to redirect me to the **home page**.
        * I want the website to remove my log in session. 

### Log Out
* As an authenticated user I want to be able to log out of my account so I can protect my account's privacy.
    * When I click the log out button
        * If I log out successfully
            * I want the website to redirect me to the **home page**.
            * I want the website to remove my log in session.
        * If I log out unsuccessfully
            * I want the website to display the log out errors so I can try again.

### Edit profile
* As an authenticated user I want to be able to edit my profile so I can personalize my account.
    * Whenever I click on _edit profile_ from my profile page
        * I want the webpage to display a form where I can edit my **username**, **email**, **password**
 * When I want to change my password I want the webpage to require password confirmation in order to successfully change it.
        * If password confirmation is unsuccessful I want the webpage to display the error message.

### Delete Account
* As an authenticated user I want to be able to delete my account so I can remove myself from the site.
    * Whenever I am on the **edit profile page**
        * I want the website to display the 'delete account button' at the bottom of the page.
            * When I click on the button to delete my account, I want the webpage to require me to enter my password to successfully delete.
                * When deletion is requested, I want the webpage to log out of my user session then remove me from the user database.
                * Upon entering an incorrect password 
                    * I want the webpage to display the error message.
                * Upon 3 unsuccessful attempts
                    * I want the webpage to log me out for security purposes.

## Car Spots
### View Car Spots
* As any user I want to be able to view all Car Spots(feed) in order to determine which car to rent
   * When I click on a car spot I want the webpage to redirect me to the specific car spot's page.

### View Specific Blog Posts
* As any user I want to be able to select a specific car spot in order to view its full content.
       * On the car spot page I want the webpage to display
           * The car spot which contains...
              * **Car Title**, **Description**, **Owner**, **Photos**, **Reviews**, **Rating**, and **Rent Button**. 
### Create Car Spots
* As an authenticated user I want to be able to create, edit, delete car spots in order to list my cars for rent
    * In the top nav-bar I will be able to click a button to navigate to a form that allows me to create a car spot
        * The form to create a post will require a title, description, and photos. 
   * On a car spot card (main feed) there will be a (...) icon that appears on **my** car spots that allows me to access edit and delete buttons 
   * On a car spot's page that belongs to me there will be edit and delete buttons.
       * The edit button will navigate me to a form with my car spot's info pre-filled. 
       * After clicking the delete button I will be prompted to confirm my request. 

### Add Rating
* As an authenticated user I want to be able to add a rating on cars
    * Underneath the average rating there will be a 5 stars that I can click on to add my rating
### Add Review
* As an authenticated user I want to be able to add a rating on cars
    * Underneath the add rating part of the website there will be a text box that I can type in to add my review.