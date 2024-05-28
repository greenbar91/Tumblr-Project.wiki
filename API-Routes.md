## Posts
* A logged in user may view all posts
    * `GET api/posts`
* User can see individual posts with all associated details
    * `GET api/posts/<post_id>`
* User can create a post
    * `POST api/posts`
* User can update their post
    * `PUT api/posts/<post_id>`
* User can delete their post
    * `DELETE api/posts/<post_id>`

## Comments
* User can view all comments on a post
    * `GET api/posts/<post_id>/comments`
* User can create a comment on a post
    * `POST api/posts/<post_id>comments/`
* User can update their comment on a post
    * `PUT api/posts/<post_id>/comments`
* User can delete their comment on a post
    * `DELETE api/posts/<post_id>/comments`
## Likes
* User can see all likes on a post
    * `GET api/posts/<post_id>/likes`
* User can like a post
    * `POST api/posts/<post_id>/likes`
* User can unlike a post
    * `DELETE api/posts/<post_id>/likes`