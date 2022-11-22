## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the profile dropdown menu.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.

## Issues

### Create issue

* As a logged in user, I want to be able to add new issue into the phases (columns/lists).
  * When I'm on the `create new issue` modal:
    * I can create a new issue.
      * Including project, title, description, assignee, reporter, attachment.

### View issues

* As a logged in user, I want to be able to view all issues on the project board page.
  * When I'm on the `/project/:projectid/boards/:boardid` page:
    * I can view the entire board with all the issues.

### Update issue

* As a logged in user, I want to be able to edit my issue by clicking issue summary (name/title) on the board page.
  * When I'm on the update issue modal:
    * I can make changes and add comments to an issue.

### Delete issue

* As a logged in user, I want to be able to delete my issue by clicking a Delete button inside the drop down menu on the board page.
  * When I'm on the `/project/:projectid/boards/:boardid` page:
    * I can click "Delete" to permanently delete a listing I have posted.


## Column

### View Phases (columns)

* As a logged in user, I will have a template of phases on the board page.
  * When I'm on the `/project/:projectid/boards/:boardid`:
    * I would like to view the phases template populated once I entered the page.

### Add Phase

* As a logged in user, I want to be able to add phase.
  * When I'm on the `/project/:projectid/boards/:boardid` page:
    * I can add the phase by clicking on the plus icon by the end of the last column.
      * I can enter the new phase name.

### Edit Phase

* As a logged in user, I want to be able to edit my phase.
  * When I'm on the `/project/:projectid/boards/:boardid` page:
    * I can click on the phase name, and then I can change the phase.

### Delete Phase

* As a logged in user, I want to be able to delete my phases by clicking on the Delete button in the drop down menu.
  * When I'm on the `/project/:projectid/boards/:boardid` page:
    * I can click "Delete" to permanently delete a phase in my board.
     