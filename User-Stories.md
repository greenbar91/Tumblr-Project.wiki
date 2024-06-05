## User Authentication

### Sign Up
* As an unregistered and unauthorized user, I want to sign up for the website through a sign-up form.

  * When I'm on the `/signup` page:

    * I want to enter my email, username, and password.
    * I want to be logged in automatically once the form is successfully submitted. So that I can seamlessly transition from being unregistered to using the site.

  * When I enter invalid data on the sign-up form:

    * I want to be notified of any failed validations.
    * I want the form fields to repopulate with my valid entries (except for the password fields).
       * So that I can correct and resubmit the form without re-entering all the information.

### Log In
* As a registered or unregistered user, I want to log in to the website through a log-in form.

  * When I'm on the `/login` page:
    * I want to enter my username or email and password.
    * I want to be logged in automatically upon successful submission of the form.
   * When I enter invalid data on the log-in form:
     * I want to be notified of any failed validations.
     * I want the form fields to repopulate with my valid entries (except for the password fields).
       * So that I can correct and resubmit the form without re-entering all the information.

### Demo User
* As an unregistered and unauthorized user, I want a clear and easily accessible button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I want to click on a Demo User button to log in and access the site as a normal user.
      * So that I can test the site's features and functionality without needing to enter credentials.

### Log Out
* As a logged-in user, I want to log out via an easy-to-find button on the navigation bar.

  * While on any page of the site:

    * I want to log out of my account and be redirected to the splash page.
      * So that I can easily log out to keep my information secure.

## User Feed

### Home Feed
* As a user that has just logged in, I want to be redirected to my Home Feed
  * I want to view all posts so that I can browse through the content shared by others
  * I want to view all comments on a post so that I can see the discussion and feedback from other users
  * I want to view the likes on a post so that I can see how popular or appreciated the post is by others
  * I want to like a post so that I can show my appreciation for the content shared by others
  * I want to unlike a post so that I can retract my like if I change my mind
### My Posts
* As a logged in user, I want to post on Rumblr
   * I want to create a post so that I can share my thoughts, images, or other content with the community
   * I want to update my posts so that I can make corrections or changes to my previously shared content.
   * I want to delete my posts so that I can remove content that I no longer wish to share
### My Comments
* As a logged in user, I want to comment on Rumblr posts
   * I want to create a comment on a post so that I can participate in the discussion or provide feedback
   * I want to update my comment on a post so that I can correct or change my input
   * I want to delete my comment from a post so that I can remove any comments I no longer wish to display
*** My Follows
* As a logged in user, I want to follow other users
    * I want to both follow and unfollow other users
    * I want to see all other users I'm following and their respective posts on my home feed