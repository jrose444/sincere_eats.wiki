#### USERS

- GET /api/users/:id - returns show page of a single user, with all of their posts and comments
- POST /api/users - sign up

#### SESSION
- POST /api/session - log in
- DELETE /api/session - log out

#### POSTS

- GET /api/posts - gets all comments for a particular user
- POST /api/posts/:id - create post
- PATCH /api/posts/:id - Edit Post
- DELETE /api/posts/:id - Update Post

#### Comments

- POST /api/posts/:id/comments - create comment
- PATCH /api/comments/:id - Edit Comment
- DELETE /api/comments/:id - Delete Comment

#### Likes

- POST /api/comments/:id/likes - create Like
- DELETE /api/likes/:id - Delete Like


