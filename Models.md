## DatabaseObject
|Responsibilities|Collaborators|
|----------------|-------------|
|Store unique item ID|DB|
|Stores reference to `DB` object that created it||
|Update state of item in attached database||
|Delete self in attached database||

## MoodEvent
|Responsibilities|Collaborators|
|----------------|-------------|
|Store date and time mood event was created|DatabaseObject|
|Store emotional state at mood eve|EmotionalState|
|Store optional location of mood event|Location|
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
|Store username of user|DatabaseObject|
|Store profile picture of user||

## Follow
|Responsibilities|Collaborators|
|----------------|-------------|
|Store ID of user following|DatabaseObject|
|Store ID of user being followed||

## FollowRequest
|Responsibilities|Collaborators|
|----------------|-------------|
|Store ID of requesting user|DatabaseObject|
|Store ID of requested user||