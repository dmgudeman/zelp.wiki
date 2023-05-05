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

`reviews`
* `GET /api/reviews/:id` - returns specific review
* `POST /api/reviews` - create a review

`business`
* `GET /api/business/` - returns information for index page of app with query strings                        
                         for tag, business, address
* `GET /api/business/:id` - returns business information for show 




