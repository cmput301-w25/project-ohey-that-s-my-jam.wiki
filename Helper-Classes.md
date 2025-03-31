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

## CommentHandler
|Responsibilities|Collaborators|
|----------------|-------------|
|Retrieve comments for a specific mood event from Firestore|FirestoreDB<Comment>|
|Load comments and retrieve associated user details|UserManager, User|
|Add a new comment to the Firestore database|FirestoreDB<Comment>|
|Return comment counts for a given mood event||
|Provide callback interfaces for comment updates and count results|Comment, CommentCallback, CommentCountsCallback|

## CustomImageSpan
|Responsibilities|Collaborators|
|----------------|-------------|
|Extend ImageSpan to customize alignment and rendering of inline images (emojis)|ImageSpan|
|Adjust vertical positioning of image spans relative to text baseline using FontMetricsInt|Paint, Canvas, Drawable| 
|Override default drawing behavior to improve emoji/image alignment visually||

## ImageHandler
|Responsibilities|Collaborators|
|----------------|-------------|
|Upload an image to Firebase Storage and return the download URL asynchronously|FirebaseStorage, UploadTask, UploadCallback|
|Load images into ImageViews using Glide (standard, blurred, and circular)|Glide, RequestOptions, ImageView| 
|Retrieve the file extension from an image Uri|MimeTypeMap, ContentResolver|
|Retrieve the file size of an image given its Uri|AssetFileDescriptor, ContentResolver|
|Define a callback interface for handling upload success/failure|UploadCallback| 

## LocationHelper
|Responsibilities|Collaborators|
|----------------|-------------|
|Request location permissions from the user|ActivityCompat, Manifest|
|Fetch the device’s current location using the fused location provider|FusedLocationProviderClient, Location|
|Convert latitude and longitude to human-readable address info (country, state, city)|Geocoder, Address, Locale| 
|Provide callback interfaces for returning location and address results or errors|LocationCallback, AddressCallback| 
|Handle success and error scenarios when retrieving location or address|Activity, runOnUiThread()| 

## TextValidator
|Responsibilities|Collaborators|
|----------------|-------------|
|Provide abstract methods for validating input fields during and after typing|TextInputEditText, TextInputLayout|
|Attach to text input fields and listen for text changes via TextWatcher|TextWatcher| 
|Trigger appropriate validation logic based on user interaction (on change vs after change)|Editable, CharSequence|

## MoodEventsManager
|Responsibilities|Collaborators|
|----------------|-------------|
|Add new mood event to offline database|[OfflineDB](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#offlinedb)|
|Sync mood events to online database|[FirestoreDB](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#firestoredb)|
|Get list of mood events of specified user from database|[MoodEvent](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#moodevent)|
|Return list of mood events with specified filter and sorting|[MoodHistoryFilter](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#moodhistoryfilter)|
|Download mood event image from online database|[User](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#user)|
|Get event image from local storage, after it's downloaded||
