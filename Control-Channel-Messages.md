A ChannelElements client opens a [websocket](./Channel-Sockets) to a ChannelElements server to participate in channels hosted by that server.  Note that a client may have multiple websockets open concurrently to different servers when channels are hosted on different servers.

Typically most of the messages carried back and forth on the websocket are delivered by the server between clients in the same channel.  But some messages are "control messages" exchanged between a client and the server for that websocket.  

All messages, including control messages, must conform to the [Channel Message specification](./Channel-Message).  The structure of the payload of all control messages is as follows:

    JSON Length:     4 bytes:  The length of the JSON Message portion of the payload to follow (not including this length field) and is big-endian
    JSON Message:   variable:  The control message encoded as a UTF-8 string encoded as a JSON object
    Binary portion: variable:  The remainder of the payload (if any) contains additional binary information (e.g., history-message)

Control messages are those whose channel and sender codes are both zero.  All control messages include a JSON-encoded portion that has the following structure (shown here using Typescript syntax):

    interface ControlChannelMessage {
      requestId?: string;
      type: string;
      details: any; // dependent on type of message
    }

The **requestId** is optional and is used for control messages that are requests for which a response is expected.  The responder will echo this same requestId in the corresponding response, allowing the requester to associate a response to the original request.  The format of the requestId is up to the original requester.  If responding to the request, this same string is returned.

The **type** field is mandatory for all messages and tells the recipient the purpose of the message.  The supported types are as follows.  Tap on a message type to see additional details.
* [**join** and **join-reply**](./Joining-a-channel):  Client's request to join a channel, and server's reply
* [**leave** and **leave-reply**](./Leaving-a-channel): Client's request to leave a channel and server's reply
* [**join-notify**, **leave-notify**](./Control-Message-Notifications):  Notifications sent by the server about presence events
* [**channel-deleted**](./Deleting-a-channel): Notification sent when an active channel has been deleted
* [**history-request**, **history-reply** and **history-message**](./Channel-History):  Client's request for historical channel messages and server's reply, plus message delivery
* [**ping** and **ping-reply**](./Ping): Socket keepalive and verification
* [**rate-limit**](./Rate-limiting):  Sent by the server to tell a client that messages on a channel may be lost because rate limits have been reached
* [**error**](./Error-notifications):  Sent by a server to indicate a general error condition to a client, such as when the server detects that the client has done something illegal like sending a packet on a channel that doesn't exist
