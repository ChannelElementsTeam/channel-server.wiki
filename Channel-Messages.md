A ChannelElements message is a binary-encoded message sent over a [websocket](./Channel-Sockets) between a ChannelElements-compatible client and server.  

Every message on these sockets has the same structure:

    Version:       2 bytes:  0xCEB1 (big-endian)
    Timestamp:     6 bytes:  milliseconds since Jan. 1, 1970 UTC, big-endian encoded
    Channel:       4 bytes:  channel code, or zero for control messages
    Sender:        4 bytes:  participant code of sender, or zero for control messages
    Behavior:      1 byte:   describes specific behaviors for handling this message
    Reserved:     15 bytes:  reserved - all zeros
    Payload:      variable:  remainder of message is binary payload whose structure is determined by the channel description

The **version** is a quick way to make sure that the message on the socket is using this ChannelElements protocol specification.  It may be extended in future to allow different message structures to co-exist on the same socket.

The **timestamp** field contains the sender's clock at the time when the message was sent.  This may be valuable for some real-time (media) protocols.  But it is also important to allow clients in a conversation to all process messages in the same sequence.  The server does not guarantee that messages will be delivered in the same order to all participants.  So, when appropriate, clients should process messages in order based on the first 14 bytes of the message, regardless of the order in which the messages were received.

Each sender is also expected to align their sending clock to the server's clock.  The server will send occasional messages to each client.  These messages contain timestamps generated using the server's clock.  The client is expected to keep track of clock skew (i.e., the difference between the client's clock and the timestamps in control messages from the server) and add this skew to the client's clock at the time each message is sent so that all clients of a given server have effectively synchronized their clocks.  However, it is important that clients ensure that timestamps they send in messages are always increasing.  Therefore clients must increment timestamps by at least 1 millisecond for each subsequent packet they send, regardless of their clock or clock skew at that time.

The **channel** field is a 32-bit code identifying the channel.  This will be filled with zeros for control channel messages.  The permanent identifier for a channel is the channelId (a GUID).  When joining a channel, this code is returned, but when joining again later, the code may be different.  While connected, this code will not change.

The **sender** field is a 32-bit code identifying the channel member that sent the message.  This will be filled with zeros for control channel messages.  This is similar to channel code, in that the permanent identifier is the memberId, and this code represents this member only for as long as they are active on the channel.  If they leave and join again, they will be assigned a new code.

The **behavior** field is a bit-field describing certain behaviors about how the service should treat this message:

    bits 7-2: reserved, must be zero
    bit 1:    stored:  if "1", this message will be stored by the server and available for others to fetch later
    bit 0:    priority: if "1", this message carries time-sensitive (media) data that will be delivered before other traffic

Note that the channel contract negotiated when it was created may allow or disallow storage and/or priority behaviors for messages on that channel.

The **reserved** field is for future use and should be populated with all zeros before sending a message.

The **payload** field contains any binary data to be carried over a channel.  When the message is on the control channel (channel and sender are zero), the payload contents are governed by the [Control Channel Message specification](./Control-Channel-Messages).  For messages in channels, the corresponding channel contract defines how to populate and interpret the contents.