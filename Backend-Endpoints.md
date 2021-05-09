<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 1.536 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β29
* Sat May 08 2021 22:29:07 GMT-0700 (PDT)
* Source doc: Untitled document
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>REST
   </td>
   <td>Route
   </td>
   <td>Purpose
   </td>
   <td>Params
   </td>
   <td>Returns
   </td>
   <td>Others
   </td>
   <td>HTTP Codes
   </td>
  </tr>
  <tr>
   <td>POST
   </td>
   <td>/user/register
   </td>
   <td>To create a new user, should return a session ID to indicate that the user is logged in and allow access to other endpoints
   </td>
   <td>username
<p>
password
<p>
name
<p>
phoneNumber
<p>
email
   </td>
   <td>_id
<p>
username
<p>
name
<p>
email
<p>
phoneNumber
<p>
isHost
<p>
roomCode
   </td>
   <td>
   </td>
   <td>201, 400, 500
   </td>
  </tr>
  <tr>
   <td>POST
   </td>
   <td>/user/login
   </td>
   <td>To login an existing user, should return session id or token.
<p>
Will also return a boolean to indicate whether user is in room to let frontend know to show “Enter Code” page or the “Room” page
   </td>
   <td>username
<p>
password
   </td>
   <td>inRoom
<p>
roomCode
   </td>
   <td>
   </td>
   <td>200, 400, 403, 500
   </td>
  </tr>
  <tr>
   <td>POST
   </td>
   <td>/user/logout
   </td>
   <td>Logs out a user by removing their cookie
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>200
   </td>
  </tr>
  <tr>
   <td>PATCH
   </td>
   <td>/user/update
   </td>
   <td>Updates the user information
   </td>
   <td>email
<p>
phoneNumber 
<p>
name 
   </td>
   <td>_id
<p>
username
<p>
name
<p>
email
<p>
phoneNumber
<p>
isHost
<p>
roomCode
   </td>
   <td>socket.io ‘update’
   </td>
   <td>200, 500
   </td>
  </tr>
  <tr>
   <td>GET
   </td>
   <td>/user
   </td>
   <td>Gets current user information
   </td>
   <td>
   </td>
   <td>_id
<p>
username
<p>
name
<p>
email
<p>
phoneNumber
<p>
isHost
<p>
roomCode
   </td>
   <td>
   </td>
   <td>200, 401, 500
   </td>
  </tr>
  <tr>
   <td>POST
   </td>
   <td>/room
   </td>
   <td>Creates a new room for use, requires the user to be logged in. Should also return code for use.
<p>
Should also add user to room in socket.io
   </td>
   <td>
   </td>
   <td>roomCode
   </td>
   <td>
   </td>
   <td>201, 401[unauth, bad cookie], 403 [forbidden, already in a room]
   </td>
  </tr>
  <tr>
   <td>POST
   </td>
   <td>/room/join
   </td>
   <td>Joins a pre-existing room, requires the user to be logged in.
<p>
Should add user to room in socket.io
   </td>
   <td>roomCode
   </td>
   <td>
   </td>
   <td>socket.io ‘update’
   </td>
   <td>200, 400, 401,  403, 500
   </td>
  </tr>
  <tr>
   <td>PATCH
   </td>
   <td>/room/leave
   </td>
   <td>User leaves room that they are currently in
<p>
Remove user in current socket room
   </td>
   <td>
   </td>
   <td>
   </td>
   <td><strong>socket.io “update”</strong>
   </td>
   <td>200, 400, 401
   </td>
  </tr>
  <tr>
   <td>GET
   </td>
   <td>/room
   </td>
   <td>Should get all related information for room that user is in
   </td>
   <td>
   </td>
   <td>host
<p>
rosters
<p>
users
   </td>
   <td>
   </td>
   <td>200, 401, 403, 400, 500
   </td>
  </tr>
  <tr>
   <td>DELETE
   </td>
   <td>/room
   </td>
   <td>Should delete room that user is the <strong>OWNER</strong> of
<p>
Will need to remove everyone from socket room and room in database
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>200, 401, 403, 400, 500
   </td>
  </tr>
  <tr>
   <td>PATCH
   </td>
   <td>/room/kick
   </td>
   <td>Must be the <strong>OWNER </strong>of the room
<p>
Will remove the user from the room matching the username in the params
   </td>
   <td>username
   </td>
   <td>
   </td>
   <td><strong>socket.io “update”</strong>
   </td>
   <td>200, 401, 403, 400, 500
   </td>
  </tr>
  <tr>
   <td>POST
   </td>
   <td>/roster
   </td>
   <td>Adds a new roster
<p>
Should update others through socket.io
   </td>
   <td>title
   </td>
   <td>_id
<p>
title
<p>
assignedUsers
<p>
   tasks
   </td>
   <td><strong>socket.io “update”</strong>
   </td>
   <td>200, 400, 401, 500
   </td>
  </tr>
  <tr>
   <td>DELETE
   </td>
   <td>/roster
   </td>
   <td>Delete a roster
<p>
Should update others through socket.io
<p>
Send a “<strong>roster_update</strong>” event that sends all relevant roster information
   </td>
   <td>rosterID
   </td>
   <td>_id
<p>
title
<p>
assignedUsers
<p>
tasks
   </td>
   <td><strong>socket.io “update”</strong>
   </td>
   <td>200, 400, 401, 500
   </td>
  </tr>
  <tr>
   <td>PATCH
   </td>
   <td>/roster/rotate
   </td>
   <td>Rotates a roster, only <strong>OWNER </strong>can rotate
<p>
Should update others through socket.io
   </td>
   <td>rosterID
   </td>
   <td> _id
<p>
title
<p>
assignedUsers
<p>
tasks
   </td>
   <td><strong>socket.io “update”</strong>
   </td>
   <td>200, 400, 401, 500
   </td>
  </tr>
  <tr>
   <td>POST
   </td>
   <td>/roster/task
   </td>
   <td>Adds a new task for a roster
<p>
Should update others through socket.io
   </td>
   <td>rosterID
<p>
assignedUserID
<p>
title
<p>
description
   </td>
   <td>_id
<p>
title
<p>
assignedUsers
<p>
tasks
   </td>
   <td><strong>socket.io “update”</strong>
   </td>
   <td>200, 400, 401, 500
   </td>
  </tr>
  <tr>
   <td>DELETE
   </td>
   <td>/roster/task
   </td>
   <td>Removes specified task for the roster
<p>
Should update others through socket.io
   </td>
   <td>rosterID
<p>
taskID
   </td>
   <td>_id
<p>
title
<p>
assignedUsers
<p>
tasks
   </td>
   <td><strong>socket.io “update”</strong>
   </td>
   <td>200, 400, 401, 500
   </td>
  </tr>
</table>

