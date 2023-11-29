# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for ScrubHub via a sign-up form.
  * When I open the signup modal:
    * I would like to be able to enter my email, username, and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  *When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed and repopulate the form with my valid entries (except my password)
    * So that I can try again without needing to refill the valid entries I entered

## Log In
* As a registered and unauthorized user, I want to be able to log in to ScrubHub via a log-in form.
  * When I open the login modal:
    *I would like to be able to enter my email and password on a clearly laid out form.
    *I would like the website to log me in upon successful completion of the lob-up form.
      *So that I can seamlessly access the site's functionality
  *When I enter invalid data on the log-up form:
    *I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      *So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup and login forms to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      *So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

# 1. Clinics
## Create Clinics
* As a logged in user, I want to be able to create a Clinic
  * When I'm on the `/clinics/new` page:
    * I can enter information for my clinic: name, address, city, state, zip code, price range, business hours, email address, phone number, description, cover image, profile image, and whether or not the clinic supports house calls, telemedicine, or on-site services.
      * So that users and visitors can find relevant information to my clinic.
    * I can select different categories that my clinic falls under
      * So that users and visitors can find my clinic based on category.

## Viewing Clinics
* As a logged in or logged out user, I want to be able to view a selection of Clinics.
  * When I'm on the landing page:
    * I can view 3 featured clinics which are suggested at random
      * So that I can explore new clinics in the area
    * I can view all clinics below the 3 featured clinics, limited to 9 at a time
      * So that I can explore all the clinics
      * So that the page does not become too long
* As a logged in or logged out user, I want to be able to view a specific Clinic and its associated Reviews and Services.
  * When I'm on the `clinics/:clinicId` page:
    * I can view the clinic's name, address, city, state, zip code, price range, business hours, email address, phone number, description, cover image, profile image, categories, and whether or not the clinic supports house calls, telemedicine, or on-site services.
    * I can view the clinic's associated Reviews and Services.

## Updating Clinics