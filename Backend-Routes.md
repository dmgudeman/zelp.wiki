# Backend Routes

## HTML

`GET/` - `StaticPagesController#FrontendIndex` 
---

## API Endpoints
---
`users`
* `GET /api/users` - returns user information for displaying comments
* `POST /api/users` - for sign up

`session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`comments`
* `GET /api/comments` - returns comments relevant to either user or restaurant
* `GET /api/comments/:id` - returns specific comment
* `POST /api/comments` - create a comment
* `PATCH /api/comments/:id` - edit comment
* `DELETE /api/comments/:id` - delete comment

`business`
* `GET /api/business` - returns information for index page of app
* `GET /api/business/:id` - returns business information for show 

`maps page`
* `GET /api/maps/:location` - returns information for desired location
* `PATCH /api/maps/:location` - edit location
I'm not sure how to access google maps yet. Perhaps the location
information should be a query string in URL?


