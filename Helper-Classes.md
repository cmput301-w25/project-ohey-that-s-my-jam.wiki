## DB
|Responsibilities|Collaborators|
|----------------|-------------|
|Interface for creating, updating, reading and deleting data from database|DatabaseObject|

## FirestoreDB
|Responsibilities|Collaborators|
|----------------|-------------|
|Get all documents in specified collection|DB|
|Update document with specified reference ID in specified collection|DatabaseObject|
|Add new document to specified collection||
|Delete document with specified reference ID from specified collection||

## OfflineDB
|Responsibilities|Collaborators|
|----------------|-------------|
|Get all rows in specified table|DB|
|Update row with specified ID in specified table|DatabaseObject|
|Add new row to specified table||
|Delete row with specified ID from specified table||

## UserManager
|Responsibilities|Collaborators|
|----------------|-------------|
|Return list of all users from online database|FirestoreDB|
|Get list of users that have requested to follow a specified user|FollowRequest|
|Get list of users that the specified user is following|User|
|Update follow collection when follow request is accepted, and delete follow request when it's rejected|Follow|
|Add a new user to database||
|Update user's username||
|Handle password reset||
|Check if username and password is correct||
|Check if username is already in use||
|Check if email exists in database||

## MoodHistoryFilter
|Responsibilities|Collaborators|
|----------------|-------------|
|Filter mood event by reason property|MoodEvent|
|Filter mood event by created date property||
|Filter mood event by emotional state||
