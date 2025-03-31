## InitialActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the first page of the app||
|Display a button for login|LoginActivity|
|Display a button for sign up|SignUpActivity|

## LoginFragment
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the login page|InitialActivity|
|Display input fields for collecting user information||
|Check if login information is correct|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Validate user input||

## SignupFragment
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the sign up page||
|Display the input fields for collecting user information||
|Send new user information to database|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Display sign up button||
|Validate user input||

## MapsFragment
|Responsibilities|Collaborators|
|----------------|-------------|
|Display mood events on a Google Map using location-based markers||
|Handle user interaction with map controls (navigating between markers, applying filters)||
|Fetch and display user's own mood events or mood events from followed users|MoodEventsManager, MoodEvent|
|Retrieve and use current location for filtering mood events within a 5km radius|LocationHelper, Location|
|Dynamically generate custom map markers using emotional state icons and usernames|BitmapDescriptor, Drawable, Canvas| 
|Handle asynchronous data updates using LiveData and ViewLifecycleOwner|LiveData, getViewLifecycleOwner()| 
|Observe mood events and update map markers accordingly|MoodEventsManager, User|
|Add random noise to coordinates to prevent marker overlap||

## UserProfileFragment 
|Responsibilities|Collaborators|
|----------------|-------------|
|Display profile page|[User](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#user)|
|Show username, profile picture, following and follower count of specified user|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Show all mood events posted by the user|[MoodHistoryController](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Controllers#moodhistorycontroller)|
|Allow user to see following or followers list|FollowListActivity|
|Allow user to see requests list|RequestsActivity|
|Allow user to add new mood event|AddMoodFragment|

## MainActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Get mood events posted by users that have accepted follow request|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Show mood events in list view|[MoodHistoryController](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Controllers#moodhistorycontroller)|
|Allow user to specify filters|[MoodHistoryFilter](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#moodhistoryfilter)|
|Allow user to add new mood event|AddMoodFragment|

## MoodEventAddEditDialogFragment
|Responsibilities|Collaborators|
|----------------|-------------|
|Display UI for creating/editing mood events|MoodEvent, DialogFragment|
|Handle mood data input, validation, and submission|TextInputEditText, ChipGroup|
|Manage optional inputs: image, location, social situation|ImageHandler, LocationHelper, SocialSituation|
|Save or update mood events via MoodEventsManager|MoodEventsManager|
|Delete existing mood event|UserManager, AlertDialog|

## MoodEventDetailsFragment
|Responsibilities|Collaborators|
|----------------|-------------|
|Display full details of a mood event (user, timestamp, emotion, etc.)|MoodEvent, User, Fragment|
|Load and show profile picture, mood image, and mood description|ImageHandler, CustomImageSpan|
|Display location and convert coordinates to address|LocationHelper|
|Handle user interaction: view profile, unfollow|UserManager, FollowHandler|
|Display, add, and manage comments on the mood event|CommentHandler, CommentAdapter|

## FollowListFragment 
|Responsibilities|Collaborators|
|----------------|-------------|
|Display username and profile pictures of following or followed users|FollowHandler, User|NavHostFragment, FollowListFragmentDirections|
|Set up ListView with appropriate adapter based on the context (followers, following, requests, people you may know|FollowersListViewAdapter, RequestsListViewAdapter|
|Search/filter users in the all list||
|Handle navigation to user profiles on list item click|UserProfileFragment| 

## FilterFragment 
|Responsibilities|Collaborators|
|----------------|-------------|
|Display a dialog UI for setting mood event filter option|DialogFragment, AlertDialog|
|Provide UI controls to select emotional states, reason text, and recent week flag|ChipGroup, Chip, TextInputEditText|
|Initialize and populate UI components based on a given FilterOptions object|FilterOptions, EmotionalState|
|Update FilterOptions object based on user interactions||
|Notify listener of selected filters when the dialog is dismissed|FilterListener|
