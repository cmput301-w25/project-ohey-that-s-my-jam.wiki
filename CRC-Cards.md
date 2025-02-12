## Models

### DatabaseObject
|Responsibilities|Collaborators|
|----------------|-------------|
|Store unique item ID|DB|
|Stores reference to `DB` object that created it||
|Update state of item in attached database||
|Delete self in attached database||

### MoodEvent
|Responsibilities|Collaborators|
|----------------|-------------|
|Store date and time mood event was created|DatabaseObject|
|Store emotional state at mood eve|EmotionalState|
|Store optional location of mood event|Location|
|Store optional trigger text of mood event||
|Store optional social situation enum ("alone", "with one other person", "with two or several people", "with a crowd")||
|Store reason text of mood event||

### Location
|Responsibilities|Collaborators|
|----------------|-------------|
|Store location information||
|Return simplified physical address||

### EmotionalState
|Responsibilities|Collaborators|
|----------------|-------------|
|Store emoji of emotional state||
|Store colour of emotional state||
|Store description of emotional state||

### User
|Responsibilities|Collaborators|
|----------------|-------------|
|Store username of user|DatabaseObject|
|Store profile picture of user||
|Store followers list||
|Store accepted following list||

### FollowRequest
|Responsibilities|Collaborators|
|----------------|-------------|
|Store ID of requesting user|DatabaseObject|
|Store ID of requested user||

## Helper Classes

### DB
|Responsibilities|Collaborators|
|----------------|-------------|
|Interface for creating, updating, reading and deleting data from database|DatabaseObject|

### FirestoreDB
|Responsibilities|Collaborators|
|----------------|-------------|
|Get all documents in specified collection|DB|
|Update document with specified reference ID in specified collection|DatabaseObject|
|Add new document to specified collection||
|Delete document with specified reference ID from specified collection||

### OfflineDB
|Responsibilities|Collaborators|
|----------------|-------------|
|Get all rows in specified table|DB|
|Update row with specified ID in specified table|DatabaseObject|
|Add new row to specified table||
|Delete row with specified ID from specified table||

### UserManager
|Responsibilities|Collaborators|
|----------------|-------------|
|Return list of all users from online database|FirestoreDB|
|Get list of users that have requested to follow a specified user|FollowRequest|
|Get list of users that the specified user is following|User|
|Update users when a follow request is accepted, and delete follow request when it's denied||

## Controllers

### MoodEventController
|Responsibilities|Collaborators|
|----------------|-------------|
|Add new mood event to offline database|OfflineDB|
|Sync mood events to online database|FirestoreDB|
|Get list of mood events of specified user from database|MoodEvent|
|Return list of mood events with specified filter and sorting|MoodEventFilter|
|Download mood event image from online database|User|
|Get event image from local storage, after it's downloaded||

### MoodEventFilter
|Responsibilities|Collaborators|
|----------------|-------------|
|||

### MapController
|Responsibilities|Collaborators|
|----------------|-------------|
|Display a map of Mood events from a filtered mood list(history/following list)|User|
|Display a map of mood events that has a location and is within 5 km of the current user location.|DatabaseController|
||MoodEvent|
||Follow|
||MoodHistory|
||EmotionalState|
||User|