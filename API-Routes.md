## Posts
* A logged in user may view all posts
    * `GET api/posts`
* User can see individual posts with all associated details
    * `GET api/posts/<int:post_id>`
* User can create a post
    * `POST api/posts`
* User can update their post
    * `PUT api/posts/<int:post_id>`
* User can delete their post
    * `DELETE api/posts/<int:post_id>`

## Comments
* User can view all comments on a post
    * `GET api/posts/<int:post_id>/comments`
* User can create a comment on a post
    * `POST api/posts/<int:post_id>comments/`
* User can update their comment on a post
    * `PUT api/posts/<int:post_id>/comments`
* User can delete their comment on a post
    * `DELETE api/posts/<int:post_id>/comments`
## Likes
* User can see all likes on a post
    * `GET api/posts/<int:post_id>/likes`
* User can like a post
    * `POST api/posts/<int:post_id>/likes`
* User can unlike a post
    * `DELETE api/posts/<int:post_id>/likes`
## Follows
* User can view who they follow
    * `GET api/following`
* User can follow another User
    * `POST api/following/<int:user_id>`
* User can unfollow another User
    * `DELETE api/following/<int:user_id>`