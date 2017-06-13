A ChannelElements client opens a [websocket](./Channel-Sockets) to a ChannelElements server to participate in channels hosted by that server.  Note that a client may have multiple websockets open concurrently to different servers when channels are hosted on different servers.

Typically most of the messages carried back and forth on the websocket are delivered by the server between clients in the same channel.  But some messages are "control messages" exchanged between a client and the server for that websocket.  

All messages, including control messages, must conform to the [Channel Message specification](./Channel-Message).  The structure of the payload of all control messages is as follows:

    JSON Length:     4 bytes:  The length of the JSON Message portion of the payload to follow (not including this length field) and is big-endian
    JSON Message:   variable:  The control message encoded as a UTF-8 string encoded as a JSON object
    Binary portion: variable:  The remainder of the payload (if any) contains additional binary information (e.g., [history-message](./Channel-History))

Control messages are those whose channel and sender codes are both zero.  All control messages include a JSON-encoded portion that has the following structure (shown here using Typescript syntax):

    interface ControlChannelMessage {
      requestId?: string;
      type: string;
      details: any; // dependent on type of message
    }

The **requestId** is optional and is used for control messages that are requests for which a response is expected.  The responder will echo this same requestId in the corresponding response, allowing the requester to associate a response to the original request.

The **type** field is mandatory for all messages and tells the recipient the purpose of the message.  The supported types are as follows.  Tap on a message type to see additional details.
* [**join**](./Joining-a-channel):  Sent by a client to join a channel
* [**join-reply**](./Joining-a-channel):  Sent by a server in response to a **join** request
* **leave**: Sent by a client to leave a channel
* **leave-reply**: Sent by a client to leave a channel
* **join-notify**:  Sent by a server to notify a client that a new participant has joined a channel
* **leave-notify**: Sent by a server to notify a client that a participant has left a channel
* [**history-request**](./Channel-History):  Sent by a client to request the server send historical messages from this channel (to catch up after joining)
* [**history-reply**](./Channel-History):  Sent by the server in reply to a **history-request**
* [**history-message**](./Channel-History):  Sent by the server to deliver one of the historical messages on this channel
* **ping**: Sent periodically by the server to a client to share the clock and to ensure that the client is still available
* **ping-reply**:  Sent by the client in response to a **ping** request
* **rate-limit**:  Sent by the server to tell a client that messages on a channel may be lost because rate limits have been reached
* **error**:  Sent by a server to indicate a general error condition to a client, such as when the server detects that the client has done something illegal like sending a packet on a channel that doesn't exist
