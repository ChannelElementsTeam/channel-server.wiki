A ChannelElements network consists of multiple service providers and multiple clients.  Anyone can develop a compliant service provider.  Anyone can operate their own service provider.  Anyone can develop a compliant client.  Any client will interoperate with multiple service providers concurrently.  Service providers do not need to know about each other.

A service provider has an internet host that handles registration and other control-related requests (such as creating channels) as well as one or more transport switches -- also internet hosts.  Clients interact with service providers using REST services to perform certain control functions and using websockets to the transport switches for exchanging messages.  A client will typically have at most one websocket open to a given transport switch.

End-to-end communication in a ChannelElements network takes place over "channels".  A channel is a conceptual association between a set of members.  Each channel member may be active or inactive at any given time on a given channel.  A member that joins a channel becomes an active "participant" in that channel and can then send and receive messages with other active participants.  A channel may also have history -- in which case a participant can send a message knowing that another member that becomes an active participant later will be able to fetch previous messages from the transport switch.  So channels can be valuable even when there are never two participants active at the same time.

Channels are multiplexed together on a "channel socket" between a client and the transport switch that is hosting that channel.  If all participants drop off of a channel, then the channel continues to exist, but when clients wish to rejoin that channel, they may find that it has been moved to a new transport switch.   In this way, the same channels can potentially last for years.  Or a channel may be created, joined by two or more participants, and then closed within seconds.  Channels can carry just about any content imaginable -- from simple text messages to real-time streaming media content.

Let's start from a new ChannelElements client that has no prior association to any specific service provider, and see what it takes to get a channel up and running.  The client proceeds as follows, using input from the user when necessary:

1. [select a channel contract](./Choosing-a-channel-contract) and configure it
2. [select a service provider](./Finding-a-server)
3. [create a channel](./Creating-a-new-channel)
4. [open a socket](./Channel-Sockets)
5. [join the channel](./Joining-a-channel)
6. [get a sharing code](./Sharing-a-channel)
7. make that share code available to one or more other people (through any means of communicating a URL, including a different channel).  

One of these people with the share code gives it to their client which will:

1. [fetch information about the share code](./Using-a-share-code)
2. [accept the invitation](./Accept-an-invitation)
3. [open a socket](./Channel-Sockets)
4. [join the channel](./Joining-a-channel)
5. [fetch history](./Channel-History)
5. send and receive messages

When anyone joins or leaves a channel, the channel server will deliver in-band control notifications telling other active participants about that change.  In this way, each client can keep track of presence of members in each channel.

