You'd like to start a new conversation with one or more other people.  To do this, you will ask your ChannelElements client to create a new channel.  Here's what will happen.

If you have not already established a default service provider, your client will ask you which provider you want to host your new channel.  Let's say that you choose https://example.org.  Your client will fetch the channel information for that provider and see if you already have an account.  If not, it will register a new account.  Read about registration [here](./Registration).

Once registration is completed, your client will use the createChannelUrl from the provider to make a REST call.  For example,

    POST https://example.org/d/channels/create
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l
    {
      "options": {
        "history": true,
        "maxHistoryCount": 1000, // messages
        "maxHistorySeconds":  7776000 // 3 months
        "priority": false, // real-time media
        "topology": "many-to-many", // or "many-to-one" or "one-to-many"
        "maxParticipants": 256,
        "maxPayloadSize": 65535, // bytes
        "maxMessageRate": 32, // messages per second
        "maxDataRate": 65535, // bytes per second
      },
      "details": {...}
    }

    200 OK
    {
      "channelId": "5fce83e1-efea-43d8-b9cb-9129881c030e",
      "transportUrl": "wss://example.org/d/s1",
      "options": {...},
      "channelUrl": "/d/channels/5fce83e1-efea-43d8-b9cb-9129881c030e"
    }

The request body is JSON-encoded with the following information:

The **options** includes information describing what you are expecting from the service provider for this channel.  These options all have default values determined by the service provider.  Different service providers may have different restrictions on what is permitted -- and that may vary depending on whether you are a free or paying customer, for example.  Braid is designed with the expectation that some providers will offer a free service that requires no explicit sign-up by the user, but may be limited in data rates or features until the user pays for a premium service.

The **history** option indicates whether you'd like the service provider to store messages exchanged on the channel.  This is valuable because it means that users who join a channel later can get the history of what has happened on a channel.  This also enables services like email where no two channel users may be online at the same time.  The **maxHistoryCount** tells the server the maximum number of messages to keep, discarding older messages when this limit is reached.  The **maxHistorySeconds** tells the server about how long to keep history messages.  Depending on the type of conversation that the channel will be used for, one or both of these limits may be useful. 

The **priority** option indicates whether clients are allowed to tag messages in this channel with a priority bit.  (See the **behavior** field in the [Channel Message specification](./Channel-Message).)  If false, the server will ignore the priority bit in messages it forwards.

The **topology** option determines if and how messages will be delivered by the server.  The default **many-to-many** means that any message sent by any active participant on the channel will be delivered to all other active participants.  **many-to-one** means that a message sent by any participant (other than the creator) will be delivered to the creator, and messages sent by the creator will be delivered to all active participants.  **one-to-many** means that only messages from the creator will be delivered and will be forwarded to all active participants.  Messages from other participants are not delivered.

The remaining option fields control other restrictions on the channel.  Some providers may choose to limit channels in various ways.  By being explicit about the maximums needed on any one channel, this may help clarify to the service provider where to impose those restrictions.

The **details** field typically includes information that will be used by all channel participants to understand the nature of how to use this channel.  This information is opaque to the server.  It is returned to those who [fetch channel details](./Fetching-information-on-a-channel).

Assuming the provider accepts the requested options, the server will respond with a 200 status code and the response is JSON-encoded and provides information about the new channel:

The **channelId** is a permanent unique identifier for this channel.

The **transportUrl** is a websocket URL that any client using this channel will have to connect to in order to access the channel.  Note that a given service provider may use multiple transport switches, so the client may have to open multiple websockets even if all of the channels are hosted by the same service provider.

The **channelUrl** is where the client can [fetch information about this channel](./Fetching-information-on-a-channel) anytime.  This is important because if the client needs to join this channel again sometime in the future, it will first need to fetch the channel details from this URL before doing so, because the transportUrl may have changed by then.

