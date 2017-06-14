When a client wants to use Braid to communicate with other clients, it needs to use a Braid service provider -- i.e., a server that will set up channels between these clients and multicast messages on those channels.

Braid is designed to allow many competing Braid service providers to co-exist.  Some clients may choose to create clients using one service providers while others may choose a different service provider.  But these clients can all interoperate because each client can connect to multiple service providers concurrently to deal with the channels that are hosted by those providers.

When a client determines that it will need to use a service provider that it hasn't used before, it must first perform a simple registration process.  This is done using a REST service to a registration URL for that service provider.  If a given internet domain supports Braid services, you will find information about it at a well-known URL relative to that domain:

    GET /braid.json
    
    200 OK
    {
      "version": 1,
      "services": {
        "providerUrl": "https://example.org/braid.json",
        "serviceHomeUrl": "https://example.org/braidServiceHome.html",
        "registrationUrl": "https://example.org/d/register",
        "accountUrl": "https://example.org/d/account",
        "createChannelUrl": "https://example.org/d/channels/create",
        "channelListUrl": "https://example.org/d/channels",
        "sharingUrl": "https://example.org/d/share"
      }
    }

The contents of the response show one possible example.  The provider is explaining how to get started with their service.  The **version** indicates the version of the Braid protocol that is supported by this service provider. 

The **registrationUrl** explains where to programmatically establish a new account with this provider.  The **serviceHomeUrl** shows where a human user can find more information about Braid services offered by this provider.  This is typically an HTML page.  Some providers may present that page differently if the credentials returned by the registration are used for Basic Authentication when fetching that URL.

    POST /d/register
    {
      identity: {...}
    }
    
    200 OK
    {
      "id": "u-aa5d59cd-9f0a-4921-8343-7f568c7bce60",
      "token": "GJ74K8weINbmiiTpXK0krxIj",
       "services": {
        "providerUrl": "https://example.org/braid.json",
        "serviceHomeUrl": "https://example.org/braidServiceHome.html",
        "registrationUrl": "https://example.org/d/register",
        "accountUrl": "https://example.org/d/account",
        "createChannelUrl": "https://example.org/d/channels/create",
        "channelListUrl": "https://example.org/d/channels",
        "sharingUrl": "https://example.org/d/share"
      },
      identity: {...}
    }

The registration POST request requires no URL parameters and _may_ contain a JSON-encoded body containing any identity information the user wants to associate with this account.  (One may wonder at the absence of a conventional username/password such as an email address.  This is intentional and is part of Braid's goal of allowing many service providers to co-exist with their own unique account systems.  For now, assume that braid services are anonymous and free.  The model allows for differentiated service providers and will be discussed at length later.)

In this example, the client has POSTed a request to the registration URL and has received credentials (**id**, **token**) that are needed for subsequent actions.  The **accountUrl** is where the client can fetch information about the account that has been registered.   The **createChannelUrl** is where the client can create a new channel to be hosted by this service provider.  The client must store this information (securely) so that it is available for future actions related to this service provider.

    GET /d/account 
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l
    
    200 OK
    {
      "id": "u-aa5d59cd-9f0a-4921-8343-7f568c7bce60",
       "services": {
        "providerUrl": "https://example.org/braid.json",
        "serviceHomeUrl": "https://example.org/braidServiceHome.html",
        "registrationUrl": "https://example.org/d/register",
        "accountUrl": "https://example.org/d/account",
        "createChannelUrl": "https://example.org/d/channels/create",
        "channelListUrl": "https://example.org/d/channels",
        "sharingUrl": "https://example.org/d/share"
      },
      "identity": {...}
    }

If the client wants to get updated information about an account, they can fetch that information using the **accountUrl** returned when they register.  This provides the latest information for using this account.  The **identity** information is the same information provided as part of the registration.  If the user wants to change the identification information, they can do that as follows:

    POST /d/account
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l
    {
      identity{...}
    }
    
    200 OK

The server will update the identity information for this account accordingly.  Note that this identity information is not shared by the service provider with other users.  When you join a channel, for example, you provide separate identity information as part of your join request that will identity you to others in the channel.  The identity information here is used only by the user of this account and this specific service provider.

Registration with this service provider is now complete.  The client is now able to create a new channel and take other actions using the new credentials.

There is another case to describe.  This is when a client has created a channel hosted by a different service provider.  When that client wants you to join their channel, they will provide a share code.  This share code is a URL from which this client can fetch certain details about the channel without providing any credentials for that URL.  The channel details returned includes a registrationUrl.  This URL tells the client that wants to join this channel that they will have to have registered using that URL before they will be able to join the channel.  So this URL is also effectively the identity of the service provider.  A client using a share code should normally check to see if it already has an account that was registered with that same URL, in which case it should use that same account for this new channel.  There is nothing in the protocol that requires this.  A client is free to register additional accounts for different channels.  But there are good reasons to reuse accounts.  In particular, each account requires a separate websocket from client to server, and separate websockets per channel will not scale.