# Welcome to Channel Elements Server!

Think about Channel Elements as a successor to email and chat.  It's a new internet protocol supporting a wide variety of modes of communication from occasional offline markup messages like email to chat-style group conversations to real-time media and gaming.  Like email, the protocol is open, and this project includes a full reference implementation of a server for that protocol.

## Why Channel Elements?

Why did we create a new communication protocol?  If you look around, the vast majority of things happening on the internet today are under the control of a handful of large corporations.  You are able to write your own email client or even your own email server and interoperate with all other email endpoints in the world.  But you can't add a new feature to Facebook or Snapchat.  You can't host your own Twitter server and connect to Twitter users.  You're not even allowed to create your own Facebook or Twitter clients.  You can add a plug-in to Slack, but good luck if you want to create an interoperable competitor.  We want a new communication platform on which everyone and anyone can innovate and participate -- not just as a user but also as a developer.

We're not waiting around for standards bodies to define this thing.  We're just doing it, and we hope a community grows around us.

On this GitHub project you'll find specifications for this new protocol.  And you'll find a full working reference implementation.  We could have played the old game and tried to keep the key pieces to ourselves, but we knew that we are more likely to gain traction if everyone knows they're playing on a level playing field.  If we can get this to take off, then we're happy to compete by innovating on top of the platform along with everyone else.

## What is Channel Elements?

There are three pieces in the system:  servers, clients, and components.  There can be many server implementations that co-exist.  There can be many client implementations that interoperate.  And there can be others that don't interoperate but use the same servers concurrently.  A single client can work with multiple servers at the same time, so that clients are not divided up into islands.  

This project covers just the server (or "service provider") portion of Channel Elements.  There is lots of interesting innovation and open protocols on the client side as well in sister projects in ChannelElementsTeam.

## How does it work?

You can read all about the details below.  But here are the basics:

The core concept is a "channel".  This is a way for two or more people (or other entities) to communicate.  A service provider hosts a channel and after clients join the channel, the service provider will deliver messages from them to other active participants in the channel.  If a participant joins (or rejoins) a channel later, they can ask the service provider for history -- allowing them to catch up on what has happened on the channel.  The service provider doesn't care about what is carried on the channel.  They are opaque binary messages as far as the service provider is concerned -- and could be encrypted end-to-end if the clients prefer.  The service provider hosts a "manifest" for each channel that allows all participants to agree on how to use that channel.  One channel might carry chat messages while another is exchanging real-time video and another channel might be used for an online game.  Even a single channel might carry a mixture of message types.  The service provider doesn't know and doesn't care.  A channel might last 2 minutes or 2 years.  It doesn't matter.

The messages are exchanged using secure websockets.  The messages are encoded in a way that ensures that Braid can be used for almost any form of digital communication.  We've considered clock synchronization, delivery sequencing, reliable transport, etc.   And we've kept it simple.  It's all based on common internet standards:  HTTPS, REST, websockets, and JSON.

## Specifications 

The following is organized from bottom to top in the belief that it is easiest to build up your understanding starting with the very basics.  Alternatively, review these in any order that works best for you.

**[Channel Messages](https://github.com/SevogleAdmin/braid-comm-server/wiki/Braid-Message)**:  what every message on a Braid socket looks like

**[Channel Control Messages](https://github.com/SevogleAdmin/braid-comm-server/wiki/Braid-Control-Messages)**:  how clients ask to join and leave channels and hear about changes

**[Channel Sockets](https://github.com/SevogleAdmin/braid-comm-server/wiki/Braid-Sockets)**:  how these sockets get created and connected

**[Joining a channel](https://github.com/SevogleAdmin/braid-comm-server/wiki/Control-Message:-JOIN-and-JOIN-REPLY)**: the control messages exchanged over the Braid socket to join a channel

**[Leaving a channel](https://github.com/SevogleAdmin/braid-comm-server/wiki/Control-Message:-LEAVE-and-LEAVE-REPLY)**: the control messages exchanged to leave a channel (permanently or temporarily)

**[Using Channel History](https://github.com/SevogleAdmin/braid-comm-server/wiki/Channel-History)**:  how to catch up with channel content that happened before you joined

**[Fetching information on a channel](https://github.com/SevogleAdmin/braid-comm-server/wiki/Fetching-Information-on-a-Channel)**: information about a channel before connecting to it

**[Fetching a list of channels](https://github.com/SevogleAdmin/braid-comm-server/wiki/Fetching-a-list-of-channels)**: fetch recent channels from a provider that you've been active on

**[Using a share code](https://github.com/SevogleAdmin/braid-comm-server/wiki/Using-a-Braid-Share-Code)**: what to do with a Braid share code someone gives you

**[Sharing a channel](https://github.com/SevogleAdmin/braid-comm-server/wiki/Sharing-a-channel)**:  how to share a Braid channel so that someone else can join

**[Registration](https://github.com/SevogleAdmin/braid-comm-server/wiki/Registration)**:  how a client gets started with a new Braid service provider

**[Creating a new channel](https://github.com/SevogleAdmin/braid-comm-server/wiki/Creating-a-new-Braid-channel)**:  how to create a new channel

**[In-band notifications](https://github.com/SevogleAdmin/braid-comm-server/wiki/Control-Message-Notifications)**:  notification control messages sent by the server to clients

**[Architecture](https://github.com/SevogleAdmin/braid-comm-server/wiki/Braid-Architecture)**: putting it all together in one big picture



