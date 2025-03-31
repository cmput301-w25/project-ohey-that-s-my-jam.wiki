## DB
|Responsibilities|Collaborators|
|----------------|-------------|
|Interface for creating, updating, reading and deleting data from database|[DatabaseObject](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#databaseobject)|

## FirestoreDB
|Responsibilities|Collaborators|
|----------------|-------------|
|Get all documents in specified collection|[DB](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#db)|
|Update document with specified reference ID in specified collection|[DatabaseObject](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#databaseobject)|
|Add new document to specified collection||
|Delete document with specified reference ID from specified collection||

## OfflineDB
|Responsibilities|Collaborators|
|----------------|-------------|
|Get all rows in specified table|[DB](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#db)|
|Update row with specified ID in specified table|[DatabaseObject](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#databaseobject)|
|Add new row to specified table||
|Delete row with specified ID from specified table||

## UserManager
|Responsibilities|Collaborators|
|----------------|-------------|
|Return list of all users from online database|[FirestoreDB](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#firestoredb)|
|Add a new user to database|[User](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#user)|
|Update user's username||
|Handle password reset||
|Check if username and password is correct||
|Check if username is already in use||
|Check if email exists in database||

## FollowHandler
|Responsibilities|Collaborators|
|----------------|-------------|
|Get list of users that have requested to follow a specified user|[FollowRequest](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#followrequest)|
|Get list of users that the specified user is following|[User](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#user)|
|Update follow collection when follow request is accepted|[Follow](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#follow)|

## MoodHistoryFilter
|Responsibilities|Collaborators|
|----------------|-------------|
|Filter mood event by reason property|[MoodEvent](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#moodevent)|
|Filter mood event by created date property||
|Filter mood event by emotional state||

## CommentHandler
|Responsibilities|Collaborators|
|----------------|-------------|
|Retrieve comments for a specific mood event from Firestore|FirestoreDB<Comment>|
|Load comments and retrieve associated user details|UserManager, User|
|Add a new comment to the Firestore database|FirestoreDB<Comment>|
|Return comment counts for a given mood event||
|Provide callback interfaces for comment updates and count results|Comment, CommentCallback, CommentCountsCallback|
## CommentHandler
|Responsibilities|Collaborators|
|----------------|-------------|
|Extend ImageSpan to customize alignment and rendering of inline images (emojis)|ImageSpan|
|Adjust vertical positioning of image spans relative to text baseline using FontMetricsInt|Paint, Canvas, Drawable| 
|Override default drawing behavior to improve emoji/image alignment visually||

