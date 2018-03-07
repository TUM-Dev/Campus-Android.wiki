This component provides a chat for the user. They automatically join chatrooms of the lectures he attends in the current semester. Furthermore, he can create private chatrooms which can be joined via QR Code.

# Structure
## Activity
* `ChatActivity`
* `ChatRoomsActivity`
* `JoinRoomScanActivity`

This component consists of two different screens. `ChatRoomsActivity` provides an overview about chatrooms the user already joined and possible chatrooms the user could join which are based on the attending lectures of the user. From this activity you can enter the `ChatActivity`, which provides the actual chat, by clicking on a chatroom. Furthermore, if the user wants to join a privat chatroom he can do this by clicking on the menu point _Enter Chatroom_ which starts the `JoinRoomScanActivity` that contains all the logic for reading the QR Code. The `ChatActivity` provides the actual chat. The user can send and receive messages and display the QR code other users need to join this room.

## Adapter
* `ChatRoomListAdapter`
* `ChatHistoryAdapter`

Before the migration to google room persistency both adapters were subclasses of `CursorAdapter`. In the course of the migration we get rid of all cursors the activities described above used for accessing data fetched via SQLite raw queries. In order to make the adapters work properly they were rewritten. Both are subclasses of `BaseAdapter` which is a common base class of implementation for an adapter that can be used in `ListView`. The `ChatRoomListAdapter` displays the different chatrooms the user has joined or could join. `ChatHistoryAdapter` displays the messages. Each message object contains information whether it is an outgoing or incoming message.

## Model
* ChatMember
* ChatMessage
* ChatPublicKey
* ChatRegistrationId
* ChatRoom
* ChatRoomAndLastMessage
* ChatRoomDbRow
* ChatVerification

These are the different models needed for the chat. 

## API
Different APIs are used by the chat. The following listing describes which functionality uses which API.
* create a chatroom:<br/>
/Api/chat/rooms/
* get a chatroom:<br/>
/Api/chat/rooms/{room}
* leave a chatroom:<br/>
/Api/chat/rooms/{room}/leave/
* sending a message:<br/>
/Api/chat/rooms/{room}/message/
* update a message:<br/>
/Api/chat/rooms/{room}/message/{message}/
* get recent messages:<br/>
/Api/chat/rooms/{room}/messages/
* get older messages:<br/>
/Api/chat/rooms/{room}/messages/{page}/
* create a member:<br/>
/Api/chat/members/
* get a member:<br/>
/Api/chat/members/{lrz_id}/
* get rooms of a member:<br/>
/Api/chat/members/{memberId}/rooms/
* get public keys of a member:<br/>
/Api/chat/members/{memberId}/pubkeys/
* upload a registration id:<br/>
/Api/chat/members/{memberId}/registration_ids/add_id
