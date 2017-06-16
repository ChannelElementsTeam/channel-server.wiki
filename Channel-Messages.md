A ChannelElements message is a binary-encoded message sent over a [websocket](./Channel-Sockets) between a ChannelElements-compatible client and server.  

Every message on these sockets has the same structure:

    Version:       2 bytes:  0xCE01 (big-endian)
    Timestamp:     6 bytes:  milliseconds since Jan. 1, 1970 UTC, big-endian encoded
    Channel:       4 bytes:  identifies the channel, or zero for control messages
    Sender:        4 bytes:  identifies the channel participant, or zero for control messages
    Behavior:      1 byte:   describes specific behaviors for handling this message
    Reserved:     15 bytes:  reserved - all zeros
    Payload:      variable:  remainder of message is binary payload whose structure is determined by the channel description

The **version** is a quick way to make sure that the message on the socket is using this ChannelElements protocol specification.  It may also be used in future to support versioning to support co-existing variants of this structure.

The **timestamp** field contains the sender's clock at the time when the message was sent.  This may be valuable for some real-time (media) protocols.  But it is also important to allow clients in a conversation to all process messages in the same sequence.  The server does not guarantee that messages will be delivered in the same order to all participants.  So, when appropriate, clients should process messages in order based on the first 14 bytes of the message, regardless of the order in which the messages were received.

Each sender is also expected to align their sending clock to the server's clock.  The server will send occasional messages to each client.  These messages contain timestamps generated using the server's clock.  The client is expected to keep track of clock skew (i.e., the difference between the client's clock and the timestamps in control messages from the server) and add this skew to the client's clock at the time each message is sent so that all clients of a given server have effectively synchronized their clocks.  However, it is important that clients ensure that timestamps they send in messages are always increasing.  Therefore clients must increment timestamps by at least 1 millisecond for each subsequent packet they send, regardless of their clock or clock skew at that time.

The **channel** field represents a 32-bit unsigned integer (big-endian) representing a code assigned by the server for this channel.  Note that every channel has a unique persistent ID that is a GUID.  The channel's ID (GUID) will never change.  But if a client disconnects from a channel and reconnects later, it is possible that the code assigned at that time may be different.  But as long as a client is continuously connected to a channel, the code will not change.

The **sender** field represents a 32-bit unsigned integer (big-endian) representing a code assigned by the server for one of the participants on the associated channel.  Like the channel code, the sender code only lasts as long as that participant remains active on the channel.  If that sender leaves and returns, they may be assigned a new code.  Each active participant is informed when another participant joins or leaves a channel.  The join notification includes identity information about that participant that can be associated with the sender code.

The **behavior** field is a bit-field describing certain behaviors about how the service should treat this message:

    bits 7-2: reserved, must be zero
    bit 1:    stored:  if "1", this message will be stored by the server and available for others to fetch later
    bit 0:    priority: if "1", this message carries time-sensitive (media) data that will be delivered before other traffic

Note that the channel manifest may allow or disallow storage and/or priority behaviors for messages on that channel.  Also, the service provider may impose limits on storage and/or burst/sustained data rates based on priority and storage.

The **reserved** field is for future use and should be populated with all zeros before sending a message.

The **payload** field can contain any binary data when carried over a channel.  Typically, the channel manifest (returned when creating a channel or accepting an invitation) defines the agreement so that all clients know how to populate and interpret the payload of messages on that channel.

When the channel code and sender code are both zero, the message is called a "control" message and goes directly from client-to-server or server-to-client.  In this case, the payload structure is specified in the [Control Channel Message specification](./Control-Channel-Messages).