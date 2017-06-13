One of the things that makes Braid special is that it supports channel history.  Messages sent on channels with the [**history** option](./Creating-a-new-channel) set to true, and having the [behavior **history** bit](./Channel-Message) set will be stored by the ChannelElements server.  The server will keep these messages as long as required based the options that were accepted when the channel was created.

Clients can fetch history for a channel at any time.  Typically they will do this after joining (or re-joining) a channel to find out what happened before they joined (or while they were away).  After joining the channel, the client sends a **history** request message to the server:

    {
      "requestId": "42",
      "type": "history",
      "details": {
        "channelId": "a6416aa2-8b44-4bdf-a662-81259faae38a",
        "before": 1497307061000,
        "after": 1497304000000,
        "maxCount": 100
      }     
    }

This [control message](./Control-Channel-Messages) asks the server for any messages between the timestamps provided.  These timestamps are in milliseconds since Jan. 1, 1970 UTC.  If **before** is omitted, the current timestamp is used by default.  If **after** is omitted, then there is no limit on the age of the messages to be fetched.  The default value for **maxCount** is 100.

The server will respond with something like this:

    {
      "requestId": "42",
      "type": "history-reply",
      "details": {
        "count": 100,
        "total": 2415
      }
    }

The **count** field indicates that the server will now proceed to send a total of 100 historical messages to the client, in reverse chronological order.  The **total** number of messages in history in the timeframe requested is 2415 in this example -- telling the client that additional messages are available if needed.  Once the client has received those 100 messages, the timestamp from the oldest message can be used as the **before** in another request to fetch additional messages.

The **after** field is typically used when the client previously left the conversation but has retained content up to that point in time.  In this case, the client only needs messages sent while it was offline -- thereby avoiding resources on processing history messages for those it is already aware of.

The server will then start sending **history-message** messages to the client.  These history messages have a standard Braid message structure, with a payload that contains both the metadata and the original message:

    Timestamp:  6 bytes:  the current time (when the history message is being sent)
    Channel:    4 bytes:  zero (because a history message is a type of control message)
    Sender:     4 bytes:  zero
    Behavior:   1 byte:   zero
    Reserved:  17 bytes:  all zeros
    Payload:   
     Metadata length:  2 bytes:  length of metadata body (not include these two length bytes) big-endian
     Metadata:         variable: UTF-8 encoded string containing JSON-encoded metadata about the attached message
     Original message: variable: the complete original message including timestamp, channel, etc., as originally sent

The metadata is JSON-encoded and looks something like this:

    {
      "timestamp": 1497307061000,
      "channelId": "a6416aa2-8b44-4bdf-a662-81259faae38a",
      "participantId": "0f6191e1-a3b5-48fb-a6e9-55c3b588cf15"
    }

This metadata is important because the channelCode and senderCode in the original message body may no longer be valid.  The recipient of the history message can use the metadata to associate the message with the original sender -- even if that sender is now offline.  (The timestamp is included only for convenience.)

**Important**:  The server will return messages whose timestamp are _less than or equal to_ the **before** timestamp requested.  It is possible that there are multiple messages from different senders with the same timestamp.  And the recipient must handle the fact that because of race conditions and because of paging, duplicate messages may be sent in the history or compared with what was already delivered in the channel in the normal fashion.  It is up to the client to remove these duplicates.