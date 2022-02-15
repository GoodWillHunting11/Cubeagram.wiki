### Sign up
- As an unregistered user, I want to be able to sign up for a website via the sign up link
	- When I'm on that sign up page, I would like to add my username, email, and password
		* I would like the website to log me in upon a successful completion. 
            * When I enter invalid information in the signup form, I would like the website to inform me of the validations I failed to pass

 
### Login
 - As a registered user, I would like to be able to login via the login form.
	 - When I'm on the login page
        * I would like to enter my username and password
            * I would like the website to log me in
- As a registered user using invalid data
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with valid entries except my password

### Demo User
 * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in
    * When I'm on either the /signup or /login pages
        - I can click on a Demo User button to log me in and allow me access as a user to give me access to all CRUD functions
           * So that I can test the site's features and functionality without needing to stop and enter credentials

### Log Out
 * As a logged in user, I want to log out via an easy to find log out button on the navigation bar
	 * While on any page of the site
		 * I can log out of my account and be redirected to the splash page for unauthenticated users
			 * So that I can easily log out to keep my information secure

# Cubeagram!

### User Home Feed

- As a logged in user, I would like to have a navigation bar
     * So that I can navigate to my profile, make a post, logout, or search for other users and posts.
- As a logged in user, I would like to have a feed of posts displayed that I can view, like, and comment on.

### Posts (CRUD)

- As a logged in user, I would like to create a new post with an Image and a Caption.
    * So that I can share my interests and other users can view, comment, and like my post
- When I try to fill out the form with an invalid image URL or a caption  with less than 3 characters
    * Then I will see error messages for the incorrect field("Invalid Image URL", "Caption must be at least 3 characters")

- As a logged in user, I would like to be directed to my home feed with my newly created post displayed at the top of the feed.
    * So that I can view my newly created post and edit or delete the post if I'd like to.

- As a logged in user, I want to be able to edit a post I created.
    * So that I can edit my caption if I didn't like what I originally put.
- When I try to fill out the form with a caption less than 3 characters.
    * Then I will see an error message for an invalid caption("Caption must be at least 3 characters")

- As a logged in user, I want to be able to delete a post I've created.

### Comments (CRUD)

- As a logged in user, I want to be able to view comments on a post.
    * So that I can see what other users think about the post.

- As a logged in user, I want to be able to comment on posts.
    * So that I can share my thoughts about a specific post.
- When I try to fill out the comment form with a comment less than 3 characters.
    * Then I will see an error message "Comment must be at least 3 characters."

- As a logged in user, I want to be able to edit my comment on a post.
   * So I can fix typos I may have made in my comment.
   * And so that I can alter my comment in the event my thoughts change about the post.
- When I try to fill out the comment form with a comment less than 3 characters.
    * Then I will see an error message "Comment must be at least 3 characters."

- As a logged in user, I want to be able to delete my comment on a post.

### Search

- As a logged in user, I would like to be able to search for other users by username.
   * So that I can find new friends
- I don't want to be able to click the search button if nothing has been filled out in the search bar. 

- As a logged in user, I would like to be able to search for posts by caption.
    * So that I can find posts relevant to what I want to see.
- I don't want to be able to click the search button if nothing has been filled out in the search bar. 

### Likes(Stretch Goal)

- As a logged in user, I would like to be able to like posts.
    * So that I can show the user who created that post, that I enjoyed the content they shared.

- As a logged in user, I would like to be able to unlike posts.
    * In the event I no longer enjoy the content of that post.
    * And if I accidentally liked the post.

### Followers(Stretch Goal)

- As a logged in user, I would like to be able to follow other users.
   * So that I can stay up to date with posts they make.

- As a logged in user, I would like to be able to unfollow users.
   * In the event I no longer enjoy the content they post.
   * And if I followed someone by accident.
