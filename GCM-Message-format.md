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
3. **message**: _integer_ - the new message id in that room - **deprecated?**

### Type 2: Update
```json
{
  "type": 2,
  "payload": {
    "packageVersion": 50,
    "sdkVersion": 14,
    "releaseDate": "21.12.1970",
    "lowestVersion": 1
  }
}
```
1. **packageVersion**: _integer_ - the version of the newest apk
2. **sdkVersion**: _integer_ - the sdk version of the newest apk
3. **releaseDate**: _integer_ - the date it was released
4. **lowestVersion**: _integer_ - lowest version which is allowed to use the api. Apps using a version below this should be blocked from accessing any apis. This is meant as emergency block if someday we want to force the users to update to a version.


### Type 3: Alamierung


