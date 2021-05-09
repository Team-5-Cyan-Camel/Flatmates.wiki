<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 0.33 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β29
* Sat May 08 2021 22:56:06 GMT-0700 (PDT)
* Source doc: Untitled document
* Tables are currently converted to HTML tables.
----->



## Server to Client socket.io Events


<table>
  <tr>
   <td>Event
   </td>
   <td>Description
   </td>
   <td>Request Body
   </td>
   <td>Expected Behaviour
   </td>
  </tr>
  <tr>
   <td><strong>update</strong>
   </td>
   <td>Indicates to the frontend that an update has occurred
   </td>
   <td>
   </td>
   <td>Frontend should update room through get method
   </td>
  </tr>
  <tr>
   <td><strong>message_update</strong>
   </td>
   <td>Indicates to frontend that a new message has been sent
   </td>
   <td>message
   </td>
   <td>Frontend should add to list of messages and render
   </td>
  </tr>
</table>



## Client to Server socket.io Events


<table>
  <tr>
   <td>Event
   </td>
   <td>Description
   </td>
   <td>Request Body
   </td>
   <td>Expected Behaviour
   </td>
  </tr>
  <tr>
   <td><strong>enter_room</strong>
   </td>
   <td>Indicates that the user has entered the room, should be called when user has a room while also logged in
   </td>
   <td>roomID
   </td>
   <td>Backend removes user from socket room
   </td>
  </tr>
  <tr>
   <td><strong>leave_room</strong>
   </td>
   <td>Sends the full room information to each socket in the room when a change has occurred
   </td>
   <td>roomID
   </td>
   <td>Backend removes user from socket room
   </td>
  </tr>
  <tr>
   <td><strong>message</strong>
   </td>
   <td>Sends message from client, to be distributed to other clients in room
   </td>
   <td>roomID
<p>
message
   </td>
   <td>Backend formats and distributes messages to all other clients in room
   </td>
  </tr>
</table>

