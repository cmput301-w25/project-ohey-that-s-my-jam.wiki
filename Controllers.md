## MoodHistoryController
|Responsibilities|Collaborators|
|----------------|-------------|
|Add new mood event to offline database|[OfflineDB](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#offlinedb)|
|Sync mood events to online database|[FirestoreDB](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#firestoredb)|
|Get list of mood events of specified user from database|[MoodEvent](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#moodevent)|
|Return list of mood events with specified filter and sorting|[MoodHistoryFilter](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#moodhistoryfilter)|
|Download mood event image from online database|[User](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#user)|
|Get event image from local storage, after it's downloaded||

## MapController
|Responsibilities|Collaborators|
|----------------|-------------|
|Get all mood events with a location property|[MoodHistoryController](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Controllers#moodhistorycontroller)|
|Get all mood events from user's following list with a location property|[User](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Models#user)|
|Filter mood events by distance|[MoodHistoryFilter](https://github.com/cmput301-w25/project-ohey-that-s-my-jam/wiki/Helper-Classes#moodhistoryfilter)|

