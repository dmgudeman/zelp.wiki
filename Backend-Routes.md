# Backend Routes

## HTML

`GET/` - `StaticPagesController#FrontendIndex` 
---

## API Endpoints
---
`users`
* `POST /api/users` - for sign up

`session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`comments`
* `GET /api/reviews` - returns reviews relevant to either user or restaurant
* `GET /api/reviews/:id` - returns specific review
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit review
* `DELETE /api/reviews/:id` - delete review

`business`
* `GET /api/business` - returns information for index page of app
* `GET /api/business/:id` - returns business information for show 

`maps page`
* `GET /api/maps/:location` - returns information for desired location
* `PATCH /api/maps/:location` - edit location
I'm not sure how to access google maps yet. Perhaps the location
information should be a query string in URL?


