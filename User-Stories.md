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

## 2. Critters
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

## 3. Bag
### View Bag
* As a logged in user, I want to be able to view what is currently in my Bag
  * When I click the bag icon:
    * I can view the critters, quantities, individual prices, and item subtotal

### Adding to Bag
* As a logged in user, I want to be able to add critters to my Bag.
  * When I am on the `/shops/:storeId` page:
    * Clicking on the critter opens a popup modal where I can pick a quantity and click a button to add critter(s) to my bag
    * I can only add critters to my bag if I don't already own the shop and the critter, and if all the critters added to the bag are from the same shop
    * If I try to add a critter from a different shop, I want to be given the option to empty my bag and start a new order or to keep my bag
* As a logged in user, my Bag which I have not yet checked out will persist after I log out and close my browser
  * So that if I leave the site and come back, I still have my cart
* As a logged out user, I want to be prompted to log in or sign up to add to bag

### Editing Bag
* As a logged in user, I want to be able to update my Bag
  * When I click the bag icon, I want to be able to change critter quantity, or remove the critter altogether

### Deleting Bag
* As a logged in user, I want to be able to empty my bag
  * If I try to add a critter from a different shop, I want to be given the option to empty my bag and start a new order or to keep my bag
  * If I delete all the critters in my bag, the bag should be emptied and order should be deleted

### Check Out
* As a logged in user, I want to be able to check out my items
  * Checking out my items empties my cart, and the order will show up in `/profile/orders`

## 4. Orders
### View Orders
* As a logged in user, I want to be able to view my orders that are "Completed", "Waiting for Pickup", and "En Route" on the `/profile/orders` page

### Edit Orders
* As a logged in user, I want to be able to update orders which are "Waiting for Pickup" or "En Route" to have the status of "Completed"
  * So that I can record whether or not I have received my goods

## 5. Addresses
### Create Addresses
* As a logged in user, I want to be able to add new Addresses to my profile.
  * When I'm on the `/profile/addresses` page:
    * I can enter information for my address: name, street address, city, state, zip code

### Viewing Addresses
* As a logged user, I want to be able to view all of my Addresses on the `/profile/addresses` page.
  * So that I can confirm which addresses I have saved and update my information accordingly.

### Updating Addresses
* As a logged in user, I want to be able to edit my Addresses by clicking an Edit button associated with the Address on the `/profile/addresses` page.
  * I can click "Edit" to make permanent changes to the Addresses I have
    * So that I can update name, street address, city, state, zip code, and other details according to my location.

### Deleting Addresses
* As a logged in user, I want to be able to delete my Addresses by clicking a Delete button associated with the Shop on the `/profile/addresses` page.
  * I can click "Delete" to permanently delete an Address I have added.
    * So that I can remove addresses that I am no longer using
  * I would like the website to confirm that I want to delete the address with a popup modal
    * So that I don't accidentally delete an address
