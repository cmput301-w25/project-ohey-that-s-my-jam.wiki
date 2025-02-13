## MoodHistoryController
|Responsibilities|Collaborators|
|----------------|-------------|
|Add new mood event to offline database|OfflineDB|
|Sync mood events to online database|FirestoreDB|
|Get list of mood events of specified user from database|MoodEvent|
|Return list of mood events with specified filter and sorting|MoodHistoryFilter|
|Download mood event image from online database|User|
|Get event image from local storage, after it's downloaded||

## MapController
|Responsibilities|Collaborators|
|----------------|-------------|
|Get all mood events with a location property|MoodHistoryController|
|Get all mood events from user's following list with a location property|User|
|Filter mood events by distance|MoodHistoryFilter|

