The [**join** message](./Joining-a-channel) is used by a client to join a channel on an active socket.  If the client closes that socket, then the server takes care of notifying all other active participants on that channel that they have left the channel.  Some client applications may want to keep a socket open but leave a channel explicitly -- typically to indicate to other channel participants that the user is no longer monitoring that channel.

To do this, the client sends a **leave** [control message](./Control-Channel-Messages) on the socket:

    {
      "requestId": "31",
      "type": "leave",
      "details": {
        "channelId": "d89aa5c8-d1aa-49f7-9afe-cd24e38fe28a",
        "permanently": false
      }
    }

The **channelId** field identifies the channel to be left.

The **permanently** field indicates whether the client is permanently leaving or only temporarily.  If not specified, this is **false** by default.  To leave a channel permanently means that you will be removed from the list of members of this channel when someone [fetches details about that channel](./Fetching-information-on-a-channel).  If you leave permanently, you can still join again later, but then will be joining as if as a new member.

The server will send back a **leave-reply** message that looks something like this:

    {
      "requestId": "31",
      "type": "leave-reply",
      "statusCode": 200,
      "details": {}
    }

Having left a channel, the participant code that you had been assigned are no longer valid for you or anyone else to use.  Messages sent on this channel with that participant code (at least until that code is recycled) will be discarded by the server.