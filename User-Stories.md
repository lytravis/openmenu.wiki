## Users

### Sign Up

* As an unregistered and/or unauthorized user, I want to be able to sign up for the website via a sign-up form.

#### **Acceptance Criteria**
- [ ] A link/button to a modal appears in the navigation for Sign Up (only when not already logged in).
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] The user is redirected to the `/home` page, and now has access to host or book an event.
- [ ] The user can visually identify they’ve been logged in/signed up by having their name displayed in the navigation bar.

### Log in

* As a registered and/or unauthorized user, I want to be able to log in to the website via a log-in form.
#### **Acceptance Criteria**
- [ ] A link/button to a modal appears in the navigation for Log In (only when not already logged in).
- [ ] After filling out the form and clicking a Submit button the user is logged in.
- [ ] The user is redirected to the `/home` page, and now has access to host or book an event.
- [ ] The user can visually identify they’ve been logged in/signed up by having their name displayed in the navigation bar.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
#### **Acceptance Criteria**
- [ ] A link/button on both the `/signup` and `/login` modal will allow an unregistered and/or unauthorized user to seamlessly access the site's features and functionality.
- [ ] The user is redirected to the `/home` page, and now has access to host or book an event.


### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
#### **Acceptance Criteria**
- [ ] Once the user clicks the log out button, the session ends.
- [ ] The user can still access the site with limited features and functionality.
- [ ] The user is redirected to the `/home` page, and now has access to host or book an event.
- [ ] To have complete access to the site's features and functionality, the user must log back in.


## Events

### Create Events

* As a logged in user, I want to be able to post a new event.
#### **Acceptance Criteria**
- [ ] When the user clicks the "Host an event" button/link on the navigation bar, the user will be redirected to a page with a form to be submited.
- [ ] Once the user submits the form, the event is created.

### Viewing Events

* As a logged in _or_ logged out user, I want to be able to view events.
#### **Acceptance Criteria**
- [ ] When the user is on the `/events` page:
  * The user can view all of the open events.
  * The user will be able to filter events by location, type, or price.
      * So that I can read and interact with the thoughts and memes of my friends.

### Updating Events

* As a logged in user, I want to be able to edit my event.
#### **Acceptance Criteria**
- [ ] When the user is on the `/users/events` page:
  * The user can view all of their hosted events.
  * Hosts can click an edit event button to edit event.

### Deleting Events

* As a logged in user, I want to be able to delete my event.
#### **Acceptance Criteria**
- [ ] When the user is on the `/users/events` page:
  * The user can view all of their hosted events.
  * Hosts can click an delete event button to remove event.


## Reservations

### Create Reservations

* As a logged in user, I want to be able to RSVP for an event.
#### **Acceptance Criteria**
- [ ] When the user is on the desired `/events/:id` page, the user is required to fill out the reservation form and clicks the "RVSP event" button/link.

### Viewing Reservations

* As a logged in or logged out user, I want to be able to view my reservations.
#### **Acceptance Criteria**
- [ ] When the user is on the `/users/events` page:
  * The user can view all of attending events

### Updating Reservations

* As a logged in user, I want to be able to edit my reservation.
#### **Acceptance Criteria**
- [ ] When the user is on the `/users/events` page:
  * The user can view all of their attending events.
  * Attendees can click an edit reservation button to edit reservation.

### Deleting Reservations

* As a logged in user, I want to be able to delete my reservation.
#### **Acceptance Criteria**
- [ ] When the user is on the `/users/events` page:
  * The user can view all of their hosted events.
  * Hosts can click an delete reservation button to remove event.
  * Once deleted, the event will no longer appear on the user event's page.


## Reviews

### Create Reviews

* As a logged in user, I want to be able to write a review for an event that I attended.
#### **Acceptance Criteria**
- [ ] When the user is on the desired `/events/:id` page, the user is may choose to fill out the review form and clicks the submit when complete.
- [ ] The user can leave a comment, or rate the event in six categories: food, value, communication, accuracy, experience, cleanliness.

### Viewing Reviews

* As a logged in or logged out user, I want to be able to view the reviews of listed events.
#### **Acceptance Criteria**
- [ ] When the user is on the desired `/events/:id`, the reviews will be displayed under the event description.
- [ ] When the user will see six individual ratings for specified categories, a weighted overall score, and any comments left from previous attendees.

### Updating Reviews

* As a logged in user, I want to be able to edit my reviews.
#### **Acceptance Criteria**
- [ ] When the user is on the `/events/:id` page:
  * The user can edit any previous reviews and click submit.

### Deleting Reviews

* As a logged in user, I want to be able to delete any of my reviews.
#### **Acceptance Criteria**
- [ ] When the user is on the `/events/:id` page:
  * The user can delete any previous reviews and click submit.

## Search (by location & availability) & Google Maps on search

### Search for events

* As a logged in or logged out user, I want to be able to search for listed events.
#### **Acceptance Criteria**
- [ ] When the user enters keywords in the search bar provided on the navigation bar, a query filters for desired results.
