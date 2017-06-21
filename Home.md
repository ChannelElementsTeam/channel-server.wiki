# Welcome to Channel Elements Server!

Think about Channel Elements as a successor to email and chat.  It's a new internet protocol supporting a wide variety of modes of communication from occasional offline markup messages like email to chat-style group conversations to real-time media and gaming.  Like email, the protocol is open, and this project includes a full reference implementation of a server for that protocol.  Unlike older communication technologies, Channel Elements is deeply integrated with a new crypto-currency called ChannelCoin.  This enables a whole range of new possibilities for how this network works -- providing end-users, advertisers, and others much more power over how communications work.

## Why Channel Elements?

Why did we create a new communication protocol?  If you look around, the vast majority of things happening on the internet today are under the control of a handful of large corporations.  You are able to write your own email client or even your own email server and interoperate with all other email endpoints in the world.  But you can't add a new feature to Facebook or Snapchat.  You can't host your own Twitter server and connect to Twitter users.  You're not even allowed to create your own Facebook or Twitter clients.  You can add a plug-in to Slack, but good luck if you want to create an interoperable competitor.  We want a new communication platform on which everyone and anyone can innovate and participate -- not just as a user but also as a developer.

We're not waiting around for standards bodies to define this thing.  We're just doing it, and we hope a community grows around us.

On this GitHub project you'll find specifications for this new protocol.  And you'll find a full working reference implementation.  We could have played the old game and tried to keep the key pieces to ourselves, but we knew that we are more likely to gain traction if everyone knows they're playing on a level playing field.  If we can get this to take off, then we're happy to compete by innovating on top of the platform along with everyone else.

## What is Channel Elements?

There are four parts to the system:  servers, clients, contracts, and components.  There can be many server implementations that co-exist.  There can be many client implementations that interoperate.  And there can be others that don't interoperate but use the same servers concurrently.  A single client can work with multiple servers at the same time, so that clients are not divided up into islands.  Contracts define how communications will work between people and other entities.  And components allow for almost unlimited flexibility in how to communicate.

This project covers just the server (or "service provider") portion of Channel Elements.  There is lots of interesting innovation and open protocols on the client side as well in sister projects in ChannelElementsTeam.

## How does it work?

You can read all about the details below.  But here are the basics:

The core concept is a "channel".  This is a way for two or more people (or other entities) to communicate.  A service provider hosts a channel and after clients join the channel, the service provider will deliver messages from them to other active participants in the channel.  If a participant joins (or rejoins) a channel later, they can ask the service provider for history -- allowing them to catch up on what has happened on the channel.  The service provider doesn't care about what is carried on the channel.  They are opaque binary messages as far as the service provider is concerned -- and could be encrypted end-to-end if the clients prefer.  Every channel has a "contract" that defines the way the service provider will handle messages on that channel, how participants shall interpret the payload of messages carried on the channel, may constrain the way participants are allowed to use the channel, and may define a payment contract between the participants and the channel creator, and between the channel creator and the service provider.  One channel may be carrying occasional messages between a small group of people -- like email, while other may be carrying real-time video from one publisher to a large number of consumers.  A channel may last for a few minutes or several months.

The messages are exchanged using secure websockets.  The messages are encoded in a way that ensures that ChannelElements can be used for almost any form of digital communication.  We've considered clock synchronization, delivery sequencing, reliable transport, etc.   And we've kept it simple.  It's all based on common internet standards:  HTTPS, REST, websockets, and JSON.  The contractual part is deeply integrated with crypto-currency concepts and [Ethereum](https://ethereum.org) in particular.  But many end-users need not be aware of these specifics.

## Details 

**[Architecture](./Architecture)**: the big picture:  read this first

### REST Services

**[Getting a service provider](./Finding-a-server)**

**[Registering](./Registration)**

**[Creating a new channel](./Creating-a-new-channel)**

**[Fetching information about a channel](./Fetching-Information-on-a-channel)**

**[Fetching a list of channels](./Fetching-a-list-of-channels)**

**[Sharing a channel](./Sharing-a-channel)**

**[Using a share code](./Using-a-share-code)**

**[Accepting an invitation](./Accept-an-invitation)**

**[Deleting a channel](./Deleting-a-channel)**

### Channel Sockets

**[Channel Sockets](./Channel-Sockets)**

**[Channel Messages](./Channel-Messages)**

**[Channel Control Messages](./Control-Channel-Messages)**

### In-Band Channel Management 

**[Joining a channel](./Joining-a-channel)**

**[Leaving a channel](./Leaving-a-channel)**

**[Using channel history](./Channel-History)**

**[Presence notifications](./Control-Message-Notifications)**

**[Channel deleted notifications](./Deleting-a-channel)**

**[Keep-alive: Ping](./Ping)**

**[Error notifications](./Error-notifications)**

**[Rate limiting](./Rate-limiting)**




