A ChannelElements network consists of multiple service providers and multiple clients.  Anyone can develop a compliant service provider.  Anyone can operate their own service provider.  Anyone can develop a compliant client.  Any client will interoperate with multiple service providers concurrently.  Service providers do not need to know about each other.

A service provider has an internet host that handles registration and other control-related requests (such as creating channels) as well as one or more transport switches -- also internet hosts.  Clients interact with service providers using REST services to perform certain control functions and using websockets to the transport switches for exchanging messages.  A client will typically have at most one websocket open to a given transport switch.

End-to-end communication in a ChannelElements network takes place over "channels".  A channel is a conceptual association between a set of members.  Each channel member may be active or inactive at any given time on a given channel.  A member that joins a channel becomes an active "participant" in that channel and can then send and receive messages with other active participants.  A channel may also have history -- in which case a participant can send a message knowing that another member that becomes an active participant later will be able to fetch previous messages from the transport switch.  So channels can be valuable even when there are never two participants active at the same time.

Channels are multiplexed together on a "channel socket" between a client and the transport switch that is hosting that channel.  If all participants drop off of a channel, then the channel continues to exist, but when clients wish to rejoin that channel, they may find that it has been moved to a new transport switch.   In this way, the same channels can potentially last for years.  Or a channel may be created, joined by two or more participants, and then closed within seconds.  Channels can carry just about any content imaginable -- from simple text messages to real-time streaming media content.

Let's start from a new ChannelElements client that has no prior association to any specific service provider, and see what it takes to get a channel up and running.  The client proceeds as follows, using input from the user when necessary:

1. [selects a channel contract](./Choosing-a-channel-contract) based on selection or input from the user,
2. [selects a service provider](./Finding-a-server) using a domain name provided by the user,
1. [registers](./Registration) with that provider (although this may not require any user involvement), 
2. [creates a new channel](./Creating-a-new-channel), 
3. [opens a socket](./Channel-Sockets) to the assigned transport switch, 
4. [joins the new channel](./Joining-a-channel) by sending a **join** control message over the socket, 
5. when requested by the user, [fetches a sharing code](./Sharing-a-channel), and 
6. makes that share code available to one or more other people (through any means of communicating a URL, including a different channel).  

One of these people with the share code gives it to their client which:

1. [fetches information about the share code]() using the share code as a URL,
2. [registers](./Registration) if the user hasn't previously registered with this service provider,
3. [accepts the invitation](./Accept-an-invitation) to become a member,
4. [opens a socket]() to the transport switch handling this channel,
5. [joins the channel]() by sending a **join** control message over the socket,
6. [uses the join-reply]() to know what other participants are active on the channel, and
7. sends messages using the channel and participant codes provided in the **join-reply**.

When anyone joins or leaves a channel, the channel server will deliver in-band control notifications telling other active participants about that change.  In this way, each client can keep track of presence of members in each channel.

