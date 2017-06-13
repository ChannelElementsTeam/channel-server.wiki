ChannelElements clients and servers communicate primarily over websockets that conform to [RFC 6455](https://tools.ietf.org/html/rfc6455).

The messages exchanged on these sockets must all conform to the [Channel Message specification](./Channel-Messages).

Some of these messages are used for control purposes, and these conform to the [Control Channel Message specification](./Control-Channel-Messages).

All other messages are carried on "channels".  A channel is a means of multicasting messages between participants on that channel.  Note the subtle distinction between participant and client.  A single client may be a participant on multiple channels.  The identity a client chooses to use on each channel may be different.  Other participants on a channel have no way to associate a participant on one channel with a participant on another -- unless they agree to exchange identity information that would make that association.

When a client finds out about a channel, that information will include a **transportUrl**.  This always uses the **wss://** scheme for secure web sockets.  (If the channel refers to an insecure **ws://** websocket, the client should proceed only if the user is fully aware that the communication may be insecure.)

For scaling reasons, a client is expected to open only one websocket to the same transportUrl.  If joining another channel, the client must check to see if it already has a socket open to the corresponding transportUrl.  If so, it can send a **join** request on that websocket.  Otherwise, it will open a new websocket to that transportUrl.

When opening the new websocket, the client will be required to provide credentials in the Authentication header along with the request.  This follows the Basic Authentication scheme defined in [RFC 7617](https://tools.ietf.org/html/rfc7617).  The username and password encoded in the Authentication header in the request come from information in the response to the registration request.  Specifically, the **id** is used as the username and the **token** is used as the password.

With the websocket open, the server will begin to send periodic **ping** control messages to which the client must respond with **ping-reply** messages.  Otherwise, nothing will be on the socket until the client sends a **join** message containing the channelId of the channel to be joined and the **identity** information to be shared with other participants in **join-notify** messages.  The server will respond with a **join-reply** message containing information about the current participants and the **senderCode** to be used by the client when sending messages to that channel.

Note that the client is required to populate the **timestamp** field in all messages sent correctly.  This is described in details in the [Channel Message specification](./Channel-Messages).

The client is free to close the websocket at any time.  The server will notify other participants of all channels that the client had joined, just as if the client had sent a **leave** request for each.  The client can later open a new websocket and will then have to send **join** messages again for any channels that are to be re-joined.  

Likewise, the client is free to **leave** a channel and later **join** it again without having closed the websocket.

Note that when the client leaves a channel and later joins it again, the assigned **channelCode** may be different the second time, and the **senderCode** assigned to this client and the sender codes for other participants may have changed.  But as long as a client has a websocket continuously open and has remained joined to a channel, these codes will not change.