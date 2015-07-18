## General layout

```json
{
  "type": 1,
  "payload": {
    "room": 1,
    "member": 1,
    "message": "hello world"
  }
}
```
1. **type**: _integer_ - describes the format of the json payload  
   * 0 - do nothing
   * 1 - Chat message
   * 2 - Update
   * 3 - Alamierung
2. **payload**: _string_ - contains a json formatted string which contains the data. This string should be parsed by the client library. The total limit of a GCM message is currently 4kBs.

### Type 0: Do nothing
This message type should do nothing but inform the server that it received this gcm notification. Refer to the backend documentation for further information

### Type 1: Chat
```json
{
  "type": 1,
  "payload": {
    "room": 1,
    "member": 1,
    "message": "hello world"
  }
}
```
1. **room**: _integer_ - the room id which has a new message
2. **member**: _integer_ - the member which posted the message
3. **message**: _integer_ - the new message id in that room - **deprecated**

### Type 2: Update
### Type 3: Alamierung


