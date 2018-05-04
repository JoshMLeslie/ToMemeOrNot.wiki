## Front End
```
/login
/signup
/ - homepage

/users/:userId - user profile
/users/:userId/edit

/posts/new - create a post
/posts/:postId - post show
/posts/:postId/edit - update a post
```

## Back End
```
api/session/new
api/session - #create, #destroy

api/users/new - new user profile
api/users/:userId - #create, #show, #destroy
api/users/:userId/edit - edit user profile

api/posts/new - post show
api/posts/:postId - #create, #show, #destroy
api/posts/:postId/edit - edit post

api/posts/:postId/comments - all comments of a post
api/posts/:postId/comments/new - new comment on a post

api/comments/:commentId - #create, #destroy
// single comments are never displayed# 
api/comments/:commentId/edit - update a comment
```
