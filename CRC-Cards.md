## Models

### DatabaseObject
|Responsibilities|Collaborators|
|----------------|-------------|
|Store unique item ID||
|Save state of item to attached database||
|Delete self from attached database||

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
|Get list of users that have requested to follow|FollowController|
|Get list of users that user is following||
|Store username of user||
|Store profile picture of user||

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

## Controllers

### FollowController
|Responsibilities|Collaborators|
|----------------|-------------|
|Given user, show the users that they can follow|User|
|Handle follow requests|DatabaseController|

### MapViewer
|Responsibilities|Collaborators|
|----------------|-------------|
|Display a map of Mood events from a filtered mood list(history/following list)|User|
|Display a map of mood events that has a location and is within 5 km of the current user location.|DatabaseController|
||MoodEvent|
||Follow|
||MoodHistory|
||EmotionalState|
||User|