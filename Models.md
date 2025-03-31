## DatabaseObject
|Responsibilities|Collaborators|
|----------------|-------------|
|Store unique item ID|[DB](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#db)|
|Stores reference to `DB` object that created it||
|Update state of item in attached database||
|Delete self in attached database||

## MoodEvent
|Responsibilities|Collaborators|
|----------------|-------------|
|Store date and time mood event was created|[DatabaseObject](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#databaseobject)|
|Store emotional state at mood eve|[EmotionalState](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#emotionalstate)|
|Store optional location of mood event|[Location](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#location)|
|Store optional trigger text of mood event||
|Store optional social situation enum ("alone", "with one other person", "with two or several people", "with a crowd")||
|Store reason text of mood event||

## Location
|Responsibilities|Collaborators|
|----------------|-------------|
|Store location information||
|Return simplified physical address||

## EmotionalState
|Responsibilities|Collaborators|
|----------------|-------------|
|Store emoji of emotional state||
|Store colour of emotional state||
|Store description of emotional state||

## User
|Responsibilities|Collaborators|
|----------------|-------------|
|Store username of user|[DatabaseObject](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#databaseobject)|
|Store profile picture of user||

## Follow
|Responsibilities|Collaborators|
|----------------|-------------|
|Store ID of user following|[DatabaseObject](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#databaseobject)|
|Store ID of user being followed||

## FollowRequest
|Responsibilities|Collaborators|
|----------------|-------------|
|Store ID of requesting user|[DatabaseObject](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#databaseobject)|
|Store ID of requested user||

## Comment
|Responsibilities|Collaborators|
|----------------|-------------|
|Stores the ID of the associated mood event|MoodEvent|
|Stores the user ID of the comment author|User|
|Holds the User object representing the author (excluded from database serialization)|User|
|Stores the timestamp of when the comment was created (server-generated)||
|Stores the textual content of the comment||

## DBSortOption
|Responsibilities|Collaborators|
|----------------|-------------|
|Store the field name to sort by|Query (Firebase Firestore)|
|Store the sorting direction (ascending or descending)||

## FilterOptions
|Responsibilities|Collaborators|
|----------------|-------------|
|Store and manage the "last 7 days" filter option ||
|Store and manage a text filter for mood reasons||
|Store, add, and reset a list of selected emotional states for filtering|[EmotionalState](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#emotionalstate)|
|Build and return a composed MoodHistoryFilter based on selected filter criteria|MoodHistoryFilter|

## FirestoreCollections
|Responsibilities|Collaborators|
|----------------|-------------|
|Define constants for each Firestore collection||
|Store the string name of each collection||
|Provide the collection name as a string via toString()||

## MoodHistoryFilter
|Responsibilities|Collaborators|
|----------------|-------------|
|Store a composed Filter object to represent mood filtering criteria|Filter|
|Store an optional DBSortOption for sorting the results|DBSortOption|
|Store optional text used for full-text search (in reason field)||
|Provide static constructors for common filter presets (e.g., recent week, public)|MoodEvent, EmotionalState|
|Combine multiple filters using addFilter methods|Filter, MoodHistoryFilter|
|Represent query logic for retrieving mood history data from Firestore||

## Privacy 
|Responsibilities|Collaborators|
|----------------|-------------|
|Define possible privacy levels for mood events||
|Provide clear distinction between public and private visibility||

## SimpleLocation  
|Responsibilities|Collaborators|
|----------------|-------------|
|Store a geographic coordinate (latitude and longitude)||
|Provide getters and setters for latitude and longitude||
|Convert to an Android Location object for system compatibility|Location (Android)|
