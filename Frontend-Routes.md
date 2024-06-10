# Frontend Routes
This web application consists of routes designed for user access and interaction.

## `/`
* This page will show a login/signup as well as a few trending posts (after scrolling will prompt signup/login)
* `GET /`


## `/login`
* This page shows a login form (modal)
* `GET /login`
* `POST /login`

## `/signup`
* An individual may create a new account. This page will display a signup form (modal).
* `GET /signup`
* `POST /signup`

### TUMBLR COMBINES login/signup modal, ASK FOR CLARIFICATION

## `/dashboard`
* This page shows the logged in users feed, consisting of followed accounts and their posts
    * `GET /dashboard`

## `/explore/trending`
* This page shows trending posts
    * `GET /posts`

## `/posts/<int:post_id>`
* This page shows a specific post with its associated comments, likes, etc
    * `GET /posts/<int:post_id>`
    * `POST /posts/<int:post_id>`
    * `PATCH /posts/<int:post_id>`
    * `POST /following/<int:user_id>`
    * `DELETE /following/<int:user_id>`

## `/following`
* This page shows all follows for current user
    * `GET /following`

## `/blogs`
* This page shows all posts of the current user
    * `GET /posts/current`

