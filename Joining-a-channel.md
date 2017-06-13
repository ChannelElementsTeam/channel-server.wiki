The **join** [control message](./Control-Channel-Messages) is sent by a client over a [Channel socket](./Channel-Sockets) to ask the service provider to join a specified channel.

    {
      "requestId": "24",
      "type": "join",
      "details": {
        "channelId": "d89aa5c8-d1aa-49f7-9afe-cd24e38fe28a",
        "participantDetails": {...},
      }
    }

The **channelId** field identifies the channel to be joined and comes from information returned from the REST call to create a channel, or from the channel information returned in the sharing process.

The **identityDetails** field contains whatever information the client wants to use to identify the user to other channel members.  This information is opaque to the server.

If successful, the server will send back a **join-reply** message that looks something like this:

    {
      "requestId": "24",
      "type": "join-reply",
      "statusCode": 200,
      "details": {
        "channelId": "d89aa5c8-d1aa-49f7-9afe-cd24e38fe28a",
        "channelCode": 24156,
        "participantId": "p-fbad0097-e29b-4030-a3b2-280b7ec3cca0",
        "participantCode": 1,
        "participants": [{
          "participantId": "p-fbad0097-e29b-4030-a3b2-280b7ec3cca0",
          "participantCode": 1,
          "details": {...},
          "isCreator": true,
          "memberSince": 1497211016,
          "lastJoined": 1497211016
        }]
    }

All replies include a **statusCode** field.  This borrows the status codes from the HTTP protocol.  A value of 200 indicates success.  Other values will be accompanied by an **errorMessage** field.

The **channelCode** field is a number between 1 and 2^32 - 1.  It is a temporary reference to this channel that will remain valid as long as the client remains active on the channel.  If the client rejoins the channel later, a new channelCode may be assigned.  This code is used by the client to populate the corresponding field in each message it sends on this channel, and to identify messages received that are part of this channel.

The **participantId** field contains a new permanent unique identifier for this participant in this channel.  If the client joins this channel again later, it will still have this identifier.  In this way, other participants can recognize the same member re-joining a conversation.

The **participantCode** field is a number between 1 and 2^32 - 1.  It is a temporary identifier for this user as a participant on this channel as long as this client remains active.  The client must insert this into every message that it sends on this channel.  

The **participants** field contains an array of participant objects describing each of the active participants in the channel.  The join-reply will include the joining user in this list.  The **details** field in each participant is opaque to the server and is based on whatever was provided to the server in the **participantDetails** field when that participant last joined the channel.
 