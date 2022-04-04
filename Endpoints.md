# Home 
* GET "/"

# Users 
* GET "/login" - display login form
* POST "/login" - login
* GET "/signup" - display signup form
* POST "/signup" -signup
* GET "/users/:id" - user profile

# Posts
* GET "/posts/:id" - detail page for a post
* GET "/new-post" - get creating a post form
* POST "/posts" - create a post
* GET "/posts/:id/edit" - get the edit post form
* PUT "/posts/:id" - update a post
* DELETE "/posts/:id - delete a post

# Comments
* GET "/posts/:id/comments" - get all the comments of a post
* GET "/new-comment" - get creating a comment form
* POST "/comments" - create a post
* GET "/comments/:id/edit" - get the edit comment form
* PUT "/comments/:id" - update a comment
* DELETE "/comments/:id - delete a comment

# Likes
* GET "/posts/:id/likes" - get all likes of a post
* POST "/posts/:id/likes" - like a post
* DELETE "/posts/:id/likes/:id" - unlike a post

# Follows
* GET "/users/:id/followers" - get all followers of a users
* POST "/users/:id/followers" - follow a user
* DELETE "/users/:id/followers" - unfollow a user