## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for Crittr via a sign-up form.
  * When I open the signup modal:
    * I would like to be able to enter my email, username, and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed and repopulate the form with my valid entries (except my password)
    * So that I can try again without needing to refill the valid entries I entered

### Log In
* As a registered and unauthorized user, I want to be able to log in to Crittr via a log-in form.
  * When I open the login modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  *When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup and login forms to allow me to visit the site as a guest without signing up or logging in.
  * When I open either the login or signup modals:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the dropdown menu.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

## 1. Shops
### Create Shops
* As a logged in user, I want to be able to create a Shop
  * When I'm on the `/profile/shops/new` page:
    * I can enter information for my shop: name, address, city, state, zip code, price range, business hours, email address, phone number, description, cover image, profile image, and whether or not the shop does deliveries or pickups.
      * So that users and visitors can find relevant information to my shop.
    * I can select different categories that my shop falls under
      * So that users and visitors can find my shop based on category.

### Viewing Shops
* As a logged in or logged out user, I want to be able to view a selection of Shops.
  * When I'm on the landing page:
    * I can view 3 featured shops which are suggested at random
      * So that I can explore new shops in the area
    * I can view all shops below the 3 featured shops, limited to 9 at a time
      * So that I can explore all the shops
      * So that the page does not become too long
* As a logged in or logged out user, I want to be able to view a specific Shop and its associated Reviews and Critters.
  * When I'm on the `/shops/:storeId` page:
    * I can view the shop's name, address, city, state, zip code, price range, business hours, email address, phone number, description, cover image, profile image, categories, and whether or not the shop supports deliveries or pickups.
    * I can view the shop's associated Reviews and Critters.
* As a logged in user, I want to be able to view a list of all my Shops
  * When I'm on the `/profile/shops` page:
    * I can view a grid layout of all of my shops
      * So that I can keep track of the shops that I am running

### Updating Shops
* As a logged in user, I want to be able to edit my Shops by clicking an Edit button associated with the Shop on the `/profile/shops` page.
  * Whenever I see my shop on the `/profile/shops`, `/shops`, or `/shops/:shopId` page:
    * I can click "Edit" to make permanent changes to the Shops I have
      * So that I can update business hours, profile images, and other details according to my availability and business plans.

### Deleting Shops
* As a logged in user, I want to be able to delete my Shops by clicking a Delete button associated with the Shop on the `/profile/shops` page.
  * Whenever I see my shop on the `/profile/shops`, `/shops`, or `/shops/:shopId` page:
    * I can click "Delete" to permanently delete a Shop I have posted.
      * So that I can close down my shop if I want to
    * I would like the website to confirm that I want to delete the shop with a popup modal
      * So that I don't accidentally delete a shop

## Critters
### Create Critters
* As a logged in user with a shop, I want to be able to create new Critters.
  * When I'm on the `/profile/critters` page or `/shops/:shopId` page where I own the shop:
    * I should be able to click on the "create critter" button.
    * I can create and add a new critter to my shop.
      * So that I can add new critters according to my business plans.

### Viewing Critters
* As a logged in or logged out user, I want to be able to view all the critters that a shop is selling.
  * When I'm on the `/shops/:storeId` page:
    * I can view all of the shop's associated critters
      * So that I can decide what to order
* As a logged in user, I want to be able to view all the critters that I am selling
  * When I'm on the `/profile/critters` page:
    * I can view all the critters I am selling
      * So that I can manage my critters

### Updating Critters
* As a logged in user, I want to be able to edit my Critters by clicking an edit button associated with the Service.
  * When I'm on the `/profile/critters` page or `/shops/:shopId` page where I own the shop:
    * I should be able to click on the "edit critter" button.
    * I can change critters offered at my shop.
      * So that I can change my critters according to my business plans

### Deleting Critters
* As a logged in user, I want to be able to delete my critters by clicking a Delete button associated with the critter.
  * When I'm on the `/profile/critters` page or `/shops/:shopId` page where I own the shop:
    * I should be able to click on the "delete critter" button.
    * I can change critters offered at my shop.
      * So that I can change my critters according to my business plans