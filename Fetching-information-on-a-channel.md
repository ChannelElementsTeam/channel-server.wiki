If you have a channelUrl that you got from creating a channel or from a share code, you can fetch information about it using a REST call:

    GET /d/channels/78de0cce-9305-487e-948e-0808e2c71c1c
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l
    
    200 OK
    {
      "channelId": "78de0cce-9305-487e-948e-0808e2c71c1c",
      "registerUrl": "/d/register",
      "transportUrl": "wss://example.org/b/s1",
      "options": {
        "history": true,
        "maxHistoryCount": 1000, // messages
        "maxHistorySeconds":  7776000 // 3 months
        "priority": false, // real-time media
        "maxParticipants": 256,
        "maxPayloadSize": 65535, // bytes
        "maxMessageRate": 32, // messages per second
        "maxDataRate": 65535, // bytes per second
      },
      "details": {...},
      "members": [{
        "participantId": "p-fbad0097-e29b-4030-a3b2-280b7ec3cca0",
        "details": {...},
        "isCreator": true,
        "memberSince": 1497211016,
        "lastActive": 1497211016
      }, ...
      ]
    }

The **transportUrl** is the key for the next step.  This is the URL to the host that is doing the switching for this channel.  For you to join this channel, your client must have a websocket open to this URL.  So if you client does not already have a websocket open to this URL, it will do this next.  Note that the same service provider may distribute channels over multiple switches, so for each channel, your client has to check to see if it needs to open a new websocket or reuse one it already has open -- based on the transportUrl.  Also note that when reconnecting to a channel later, your client will fetch the channel again as above to see if the transportUrl has changed.

The **options** field contains information about the channel that was negotiated when the channel was created.  This tells your client what it can expect when using this channel.  For example, if **history** is true, your client will be able to fetch some or all of the messages that have been exchanged over that channel before now.

The **details** field contains information provided when the channel was created.  This opaque to the server, and is usually used for clients to agree on how the channel will be used.

The **members** field lists everyone that has joined the channel and not explicitly "unjoined", regardless of whether they are currently active or not.  When your client actually joins the channel, you will be able to see and monitor who are the active participants.
