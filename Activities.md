## InitialActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the first page of the app||
|Display a button for login|LoginActivity|
|Display a button for sign up|SignUpActivity|

## LoginActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the login page|ProfileActivity|
|Display input fields for collecting user information||
|Check if login information is correct|UserManager|
|Displays forgot password button|ForgotPasswordActivity|
|Validate user input||

## SignupActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the sign up page||
|Display the input fields for collecting user information||
|Send new user information to database|UserManager|
|Display sign up button||
|Validate user input||

## ForgotPasswordActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display forgot password page||
|Display email input field||
|Display send email button|ResetPasswordActivity|
|Check if user's email is in database|UserManager|

## ResetPasswordActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the reset password page||
|Send reset password email|UserManager|
|Display input field to enter reset code||
|Display input fields to update passowrd||
|Display reset password button||

## MapActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display map of mood events using Google Maps API|Location|
|Allow the user to filter mood events|MoodHistoryController|
||MoodHistoryFilter|
||User|

## ProfileActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display profile page|User|
|Show username, following and follower count of specified user|UserManager|
|Show all mood events posted by the user|MoodHistoryController|
|Allow user to see following or followers list|FollowListActivity|
|Allow user to see requests list|RequestsActivity|
|Allow user to add new mood event|AddMoodFragment|

## FeedActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Get mood events posted by users that have accepted follow request|UserManager|
|Show mood events in list view|MoodHistoryController|
|Allow user to specify filters|MoodHistoryFilter|
|Allow user to add new mood event|AddMoodFragment|

## AddMoodFragment
|Responsibilities|Collaborators|
|----------------|-------------|
|Display new mood event options|MoodHistoryController|
|Show possible emotional states|EmotionalState|
|Display button to add location|Location|
|Display button to attach an image||
|Display button to post mood||

## MoodActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Show details of mood event|MoodEvent|
|Display button to edit mood event||
|Enable input fields when editing mode is on||
|Display button to save updated mood event||

## RequestsActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display the usernames and profile pictures of user that have requested to follow|UserManager|
|Handle follow request approval or rejection|User|
||FollowRequest|

## FollowListActivity
|Responsibilities|Collaborators|
|----------------|-------------|
|Display username and profile pictures of following or followed users (specified by argument)|UserManager|
|Display button to view a user's full profile|ProfileActivity|