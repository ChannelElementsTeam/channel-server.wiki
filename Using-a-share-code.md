Suppose someone sends you a ChannelElements share code, inviting you to join a channel.  What do you do with it?

The first thing you need is a ChannelElements client.  If we are successful you may have many to choose from.  Some might be web applications that you reach in your browser.  Others may be native apps on your laptop or phone.  In any case, each client will have a place where you can enter the share code you have received.  Here's what happens when you enter that share code.  

A ChannelElements share code is a URL.  Your client will fetch the information at that URL.  For example:

    GET https://example.org/d/invitation/3YfUU2f

    202 OK
    {
      "providerUrl": "https://example.org/channel-elements.json",
      "registrationUrl": "https://example.org/d/register",
      "details": {...}
    }

Notice that no credentials have been provided when you fetch this share code.  That's because you don't really know which provider is handling it.  Note that the client should make no assumptions about which provider is associated with a share code based on the URL's domain or prefix.  Each time a client processes a new share code, it must go through this two-step process.

Notice that the status code return is 202, rather than 200.  This means that you have successfully fetched the basic sharing information, but you are not complete.

The information returned includes the **registrationUrl** and **providerUrl** which tells you about the provider.  The **details** provides the metadata provided by the client that created this share code, if any.

The next step is for the client to determine whether it already has credentials for this providers.  If not, then it will use the **registrationUrl** to register and get a new set of credentials.  Using these credentials, the client repeats the request, but this time using those credentials:

    GET https://example.org/d/invitation/3YfUU2f
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l

    200 OK
    {
      "channelId": "78de0cce-9305-487e-948e-0808e2c71c1c",
      "channelUrl": "https://example.org/d/channels/78de0cce-9305-487e-948e-0808e2c71c1c",
      "registerUrl": "https://example.org/d/register",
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
      "isCreator": false,
      "memberCount": 34,
      "recentlyActiveMembers": [{
        "participantId": "p-fbad0097-e29b-4030-a3b2-280b7ec3cca0",
        "details": {...},
        "isCreator": true,
        "memberSince": 1497211016,
        "lastActive": 1497211016
      }, ...
      ],
      "created": 1497479139000,
      "lastUpdated": 1497479139000
    }

On this second pass, using credentials, the server provides the information about the channel that has been shared.  This is exactly the same information that the client would receive by [fetching the channel information](./Fetching-information-on-a-channel).

With these channel details, your client will open a websocket to the **transportUrl** (if it didn't already have one open).  Note that credentials are required (based on registration) to connect to the websocket.  This uses Basic Authentication -- meaning that the credentials must be used to create an Authorization header -- just like using other REST services.

With the websocket open, your client is now able to take the last step to join the channel by sending a [**join**](./Joining-a-channel) message.  If appropriate, your client may also fetch some or all of the history for the channel.