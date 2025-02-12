### DatabaseObject
|Responsibilities|Collaborators|
|----------------|-------------|
|Store unique item ID||
|Save state of item to attached database||
|Delete self from attached database||

### MoodEvent
|Responsibilities|Collaborators|
|----------------|-------------|
|Store mood event information|DatabaseObject|

### MapViewer
|Responsibilities|Collaborators|
|----------------|-------------|
|Display a map of Mood events from a filtered mood list(history/following list)|User|
|Display a map of mood events that has a location and is within 5 km of the current user location.|DatabaseController|
||MoodEvent|
||Follow|
||MoodHistory|
||EmotionalState|
|User||