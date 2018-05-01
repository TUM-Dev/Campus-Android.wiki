This page describes the payload of a message received via FCM (Firebase Cloud Messaging). The whole object is the payload of the FCM Message - do not confuse the payload of the message with the payload of the FCM message, these are two different things. Structure is as follows:

FCM Message -> FCM Payload -> TCA Message -> TCA Payload

## General layout

```json
{
  "type": 1,
  "notification": 0,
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
   * 3 - Alert
2. **notification**: _integer_ - notification id on the server (PK)
3. **payload**: _string_ - contains a json formatted string which contains the data. This string should be parsed by the client library. The total limit of a FCM message is currently 4kBs.

### Type 0: Do nothing
This message type should do nothing but inform the server that it received this FCM notification. Refer to the backend documentation for further information

### Type 1: Chat
```json
{
  "type": 1,
  "notification": 0,
  "payload": {
    "room": 1,
    "member": 1,
    "message": -1
  }
}
```
1. **room**: _integer_ - the room id which has a new message
2. **member**: _integer_ - the member which posted the message
3. **message**: _integer_ - only used when a message gets *updated* - otherwise null

### Type 2: Update
```json
{
  "type": 2,
  "notification": 0,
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
3. **releaseDate**: _integer_ - the date the version was released
4. **lowestVersion**: _integer_ - lowest version which is allowed to use the api. Apps using a version below this should be blocked from accessing any apis. This is meant as emergency block if someday we want to force the users to update to a version.


### Type 3: Alert
```json
{
  "type": 3,
  "notification": 0,
  "payload": {
    "silent": false
  }
}
```
1. **title**: _string_ - warning title to show in notification
2. **text**: _string_ - information text to display when notification gets clicked
3. **signature**: _string_ - RSA Signature of title+text
4. **silent**: _boolean_ - play some sort of sound if false (e.g.: beeping)



