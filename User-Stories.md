# Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent recipes/recommendations.
      * So that I can easily log out to keep my information secure.


<br></br>
# Recipes

### Post Recipes

* As a logged in user, I want to be able to post recipes.
  * When I'm on the `/recipes/post` page:
    * I can post an image, ingredients, and instructions.
      * So that I can share my recipe with others.

### View Recipes
* As a logged in user, I want to be able to view all the recipes that have been posted.
  * When I'm on the `/recipes` page:
    * I can view all of the recipes that have been posted.
      * So that I can see all recipes in one place.

* As a logged in user, I want to be able to view a specific post and its details .
  * When I'm on the `/recipes/:id` page:
    * I can view the content of the post, as well as the associated comments and likes.
      * So that I can see what my post looks like to others.

* As a logged in user, I want to be able to view all the recipes that have been posted.
  * When I'm on the `/users/:id` page:
    * I can view all of the recipes that I have posted.
      * So that I can see all of my recipes in one place.

### Updating Recipe

* As the owner of the Recipe, I want to be able to edit the details of my recipe with an edit button
  * When I'm on the `/recipes/:id` page:
    * I can click "Edit" to change my recipe information.
      
### Deleting Recipe

* As a logged in user, I want to be able to delete my recipe by clicking a Delete button associated with the recipe.
  * When I'm on the `/recipes/:id` pages:
    * I can click "Delete" to permanently delete an recipe and all of its associated reviews.
      

<br></br>
# Reviews

### Create Reviews

* As a logged in user, I want to be able to review a recipe.
  * When I'm on the `/recipes/:id` page:
    * I can create a review on a recipe.
      * So that I can give an opinion on the recipe.

### Viewing Reviews

* As a user, I want to be able to view all the reviews on a recipe.
  * When I'm on the `/posts/:id/` page:
    * I can view all of the reviews.
      * So that I can see how good a recipe is.


### Updating Reviews

* As the owner of the review, I want to be able to edit my review by clicking an Edit button associated with the review anywhere that the review appears.
  * When I'm on the `/posts/:id/` pages:
    * I can click "Edit" to update my review.
      * So that if I change my opinion on a recipe my review reflects it.
      
### Deleting Comments

* As the owner of the review, I want to be able to delete my review by clicking a Delete button associated with the review.
  * When I'm on the `/posts/:id/` pages:
    * I can click "Delete" to permanently delete a review.
      

<br></br>
# Recipe Box 

### Adding Recipe to Recipe Box

* As a logged in user, I want to be able add a recipe to my personal recipe box.
  * When I'm on the `/recipes/:id` page:
    * I can click a button to add the recipe to my recipe box.
      * So that I can save the recipe to make later.

### Viewing Recipe Box

* As a logged in user, I want to be able to view all recipes in my recipe box.
  * When I'm on the `/recipebox` page:
    * I can view all of the recipes I have saved.
      * So that I can see what recipe I want to make.
      
### Deleting Recipe from Recipe Box

* As a logged in user, I want to be able to remove recipes from my recipe box.
  * When I'm on the `/recipes/:id or /recipebox` page:
    * I can click the same button used to add the recipe to remove the recipe.



<br></br>
# Grocery List

### Create list of ingredients 

* As a logged in user, I want to create a list of ingredients to use.
  * When I'm on the `/grocerylist` page:
      * I want to be able make a list of ingredients

### Viewing Grocery List

* As a logged in user, I want to be able to view all my grocery lists
  * When I'm on the `/grocerylist` page:
    * I can view all of the lists that I created.
      * So that I can see all my lists in one place.

* As a logged in user, I want to be able to view a specific list and its details .
  * When I'm on the `/grocerylist/:id` page:
    * I can view the content of the list, as well as whether I have obtained a specific ingredient.
      * So that I can see what I still need to buy.

### Updating Grocery

* As a logged in user, I want to be able to edit my review by clicking an Edit button associated with the review anywhere that the review appears.
  * When I'm on the `/posts/:id/` pages:
    * I can click "Edit" to update my review.
      * So that if I change my opinion on a recipe my review reflects it.

### Deleting a Grocery List

* As a logged in user, I want to be able to delete a grocery list.
  * When I'm on a user's `/grocerylist` page:
    * I can click the "Delete" button to remove the list.
