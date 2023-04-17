## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As an authenticated user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Places

### Create a place
  * As an authenticated user, I can create a place using the create a place page to add name, address, city, country, lat, lng, description, category, cover picture.
  * As an authenticated user, if I miss any input while creating a place, I want useful error messages (a.k.a. validation). If the image URL is not valid, a default image will be shown on the place detail page.
  * As an authenticated user, when I successfully create a place, I want to see its details immediately.

### Manage user places
  * As an authenticated user, I want to be able to view the places I created on my profile page.
  * As an authenticated user, I want to be able to update a place I created on my profile page.
  * As an authenticated user, I want to be able to delete a place I created on my profile page.

### Feature: Update a place
  * As an authenticated user, I want to update a place I created with updated name, address, city, country, lat, lng, description, category, cover picture.

### Feature: Delete a place
  * As an authenticated user, I want to delete a place I created.
  * As an authenticated user, I want to be prompted to confirm deleting a place before it happens.


## Products

### Create a product
  * As an authenticated user, I can create a product using the create a product page to add a product name, a price, a description, and a cover picture.
  * As an authenticated user, if I miss any input while creating a product, I want useful error messages (a.k.a. validation). If the image URL is not valid, a default image will be shown on the product detail page.
  * As an authenticated user, when I successfully create a product, I want to see its details immediately.

### Manage user products
  * As an authenticated user, I want to be able to view the products I created on my profile page.
  * As an authenticated user, I want to be able to update a product I created on my profile page.
  * As an authenticated user, I want to be able to delete a product I created on my profile page.

### Feature: Update a product
  * As an authenticated user, I want to update a product I created with an updated name, an updated price, an updated description, and an updated cover picture.

### Feature: Delete a product
  * As an authenticated user, I want to delete a product I created.
  * As an authenticated user, I want to be prompted to confirm deleting a product before it happens.