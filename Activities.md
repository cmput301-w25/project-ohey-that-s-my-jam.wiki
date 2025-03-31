## InitialActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the first page of the app||
|Display a button for login|LoginActivity|
|Display a button for sign up|SignUpActivity|

## LoginFragment
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the login page|ProfileActivity|
|Display input fields for collecting user information||
|Check if login information is correct|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Displays forgot password button|ForgotPasswordActivity|
|Validate user input||

## SignupActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the sign up page||
|Display the input fields for collecting user information||
|Send new user information to database|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Display sign up button||
|Validate user input||

## ForgotPasswordActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display forgot password page||
|Display email input field||
|Display send email button|ResetPasswordActivity|
|Check if user's email is in database|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|

## ResetPasswordActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the reset password page||
|Send reset password email|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Display input field to enter reset code||
|Display input fields to update passowrd||
|Display reset password button||

## MapsFragment
|Responsibilities|Collaborators|
|----------------|-------------|
|Display map of mood events using Google Maps API|[Location](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#location)|
|Allow the user to filter mood events|[MoodHistoryController](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Controllers#moodhistorycontroller)|
||[MoodHistoryFilter](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#moodhistoryfilter)|
||[User](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#user)|

## ProfileActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display profile page|[User](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#user)|
|Show username, profile picture, following and follower count of specified user|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Show all mood events posted by the user|[MoodHistoryController](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Controllers#moodhistorycontroller)|
|Allow user to see following or followers list|FollowListActivity|
|Allow user to see requests list|RequestsActivity|
|Allow user to add new mood event|AddMoodFragment|

## FeedActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Get mood events posted by users that have accepted follow request|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Show mood events in list view|[MoodHistoryController](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Controllers#moodhistorycontroller)|
|Allow user to specify filters|[MoodHistoryFilter](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#moodhistoryfilter)|
|Allow user to add new mood event|AddMoodFragment|

## AddMoodFragment
|Responsibilities|Collaborators|
|----------------|-------------|
|Display new mood event options|[MoodHistoryController](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Controllers#moodhistorycontroller)|
|Show possible emotional states|[EmotionalState](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#emotionalstate)|
|Display button to add location|[Location](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#location)|
|Display button to attach an image||
|Display button to post mood||

## MoodActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Show details of mood event|[MoodEvent](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#moodevent)|
|Display button to edit mood event||
|Enable input fields when editing mode is on||
|Display button to save updated mood event||

## RequestsActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the usernames and profile pictures of user that have requested to follow|[UserManager](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#usermanager)|
|Handle follow request approval or rejection|[User](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#user)|
||[FollowRequest](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#followrequest)|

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
