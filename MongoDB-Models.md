## User: Document
username: String
password: String
isHost: Boolean
roomCode: Room._id
email: String,
name: String
phoneNumber: String,
sessionID: String,

## Room: Document
host: User._id
rosters: [Roster]
users: [User._id]

## Roster: Subdocument
title: String
tasks: [Task]
assignedUsers: [User._id]

## Task: Subdocument
title: String
description: String
userIndex: Number
