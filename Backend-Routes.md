# User-facing routes

## `/users/login`

### Log in page

This page displays a log in form

* `GET /users/login`
* `POST /users/login`



## `/users/signup`

This page displays a signup form.

### Sign up page

* `GET /users/signup`
* `POST /users/signup`



## `/`

This page displays a landing page with a welcome message, and a link to signup or login.

* `GET /`


## `/home`

This page displays the users calendar with their RSPVs, it also displays Events that are happening the soonest, and that have the most RSPVs. 

* `GET /home`



## `/events`

This page displays all events, this page is where users can search for events, and filter them. Users can post new events on this route as well.

* `GET /events`
* `POST /events`


## `/event/new`

This page displays a form to post a new event.

* `GET /event/new`
* `POST /event/new`



## `/event/:id`

This page displays an individual Event with associated RSVPS and comments. Logged in users can RSVP for the event and add it to their calendar. Owners of the event can update or delete the event from here.

* `GET /event/:id`
* `PUT /event/:id/`
* `DELETE /event/:id/`


## `/profile`

this page displays a users username, picture, description, vehicle information. It also will display their calendar of RSVPed events, with a preview of each event on the calendar to the side, or a hover effect. Users can also update their profile here.

* `GET /profile`
* `PUT /profile`

