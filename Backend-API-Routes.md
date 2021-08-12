# User-facing routes

## `/session/login`

This route takes login information and signs the user in

* `POST /session/login`



## `/session/logout`

This route will log out the user

* `POST /session/logout`



## `/session/signup`

This route takes the signup information and creates a new user and logs them in.

* `POST /session/signup`



## `/api/rsvp`

This route returns the users RSPVs, as well as creates RSPVs and deletes them

* `GET /api/rsvp`
* `POST /api/rsvp/:id`
* `DELETE /api/rsvp/:id`



## `/api/events/home`

This return Events that are happening the soonest, and that have the most RSPVs. 

* `GET /api/events/home`



## `/api/events`

This route returns events based on a search, and or a filter. Users can post new events or delete them on this route as well.

* `GET /api/events`
* `POST /api/events`



## `/api/event/:id`

This route returns an individual Event with associated RSVPS and comments. 

* `GET /api/event/:id`
* `PUT /api/event/:id/`
* `DELETE /api/event/:id/`


