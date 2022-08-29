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
# Image

### Post Image

* As a logged in user, I want to be able to post images.
  * When I'm on the `/feed or /myfeed` page:
    * I can post an image and provide the necessary details.
      * So that I can share my life with others.

### View Image
* As a logged in user, I want to be able to view all the images that I have posted.
  * When I'm on the `/users/:id` page:
    * I can view all of the images that I have posted.
      * So that I can see all of my posts in one place.

* As a logged in user, I want to be able to view a specific post and its details .
  * When I'm on the `/posts/:id` page:
    * I can view the content of the post, as well as the associated comments and likes.
      * So that I can see what my post looks like to others.

### Updating Image

* As the owner of the image, I want to be able to edit the details of my image an Edit button associated with the image anywhere that the image appears.
  * When I'm on the `/posts/:id` page:
    * I can click "Edit" to change my image information.
      
### Deleting Image

* As a logged in user, I want to be able to delete my image by clicking a Delete button associated with the image.
  * When I'm on the `/posts/:id` pages:
    * I can click "Delete" to permanently delete an image and all of its associated comments and likes.
      

<br></br>
# Comments

### Create Comments

* As a logged in user, I want to be able to comment on a post.
  * When I'm on the `/ or /posts/:id` page:
    * I can create a comment on an image.
      * So that I can communicate with the users that posted the image.

### Viewing Comments

* As a logged in user, I want to be able to view all the comments on an image.
  * When I'm on the `/posts/:id/` page:
    * I can view all of the comments.
      * So that I can interact with people that are commenting on the same image.


### Updating Comments

* As the owner of the comments, I want to be able to edit my comment by clicking an Edit button associated with the comment anywhere that the comment appears.
  * When I'm on the `/posts/:id/` pages:
    * I can click "Edit" to update my comment.
      
### Deleting Comments

* As the owner of the comments, I want to be able to delete my comment by clicking a Delete button associated with the comment.
  * When I'm on the `/posts/:id/` pages:
    * I can click "Delete" to permanently delete a comment.
      

<br></br>
# Likes 

### Like an image

* As a logged in user, I want to be able to like a image.
  * When I'm on the `/ or /posts/:id` page:
    * I can like an image.
      * So that I can show that I liked the post.

### Viewing likes

* As a logged in user, I want to be able to view all likes on a particular image.
  * When I'm on the `/feed or /posts/:id` page:
    * I can view all of the likes.
      * So that I can see how popular the post is.
      
### Deleting like

* As a logged in user, I want to be able to delete my like by clicking the "Like" button a second time.
  * When I'm on the `/ or /post/:id` page:
    * I can click the "like" button to remove my like.

### **Future implementation:
* Likes on comments
 * When I click the like button on comment I am able to like and unlike the comment itself

<br></br>
# Followers and feed

### Follow a user

* As a logged in user, I want to follow other users.
  * When I'm on another user's `/users/:id` page:
      * I want to be able to be follow a user's profile

### Deleting a follow

* As a logged in user, I want to be able to unfollow a user by clicking the "Follow" button a second time.
  * When I'm on a user's `/users/:id` page:
    * I can click the "Follow" button again to unfollow.

### Viewing users that follow a profile

* As a logged in user, I want to be able to view all of the people that the profile is following.
  * When I'm on the `/users/:id/followed` page:
    * I can view all of the users that I follow
      * So that I can see who I follow. 

### Viewing all the followers of a profile

* As a logged in user, I want to be able to view all of the people that are following a certain profile.
  * When I'm on the `/users/:id/followers` page:
    * I can view all of the users that follow my profile
      * So that I can see the users that follow me. 


### Feed
* As a logged in user, I want to be able to see what the users that I have followed have posted
   * when I am on my `/myfeed` page:
     * I can view the posts from other users that I have followed
