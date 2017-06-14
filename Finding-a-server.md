ChannelElements clients may or may not be associated with a specific service provider.  (Clients are required to work with multiple service providers even if one is preconfigured.)

Assuming it is not, when the user wants to create a new channel, the client will ask for which provider to use to host that channel.  Typically, the client will enter (or choose from a list) the domain associated with that provider, such as "example.org".

The client will first check to see if this is a fully qualified URL that includes a path.  If so, the client will use that URL to fetch provider information.  If the user has provided a URL without a scheme, the default scheme should be **https**.  If no path is included in the user's entry, the client should assume that the path is **/channel-elements.json**.

Having determined the appropriate URL, the client fetches the service provider information:

    GET https://example.org/channel-elements.json
    
    200 OK
    {
      "protocolVersion": "0.1.0",
      "services": {
        "providerUrl": "https://example.org/channel-elements.json",
        "serviceHomeUrl": "https://example.org/channelElementsServices.html",
        "registrationUrl": "https://example.org/d/register",
        "accountUrl": "https://example.org/d/account",
        "createChannelUrl": "https://example.org/d/channels/create",
        "channelListUrl": "https://example.org/d/channels",
        "sharingUrl": "https://example.org/d/share"
      },
      "provider": {
        "name": "Bob's Services",
        "logo": "https://example.org/bob/channel-elements/logo.png",
        "homepage": "https://example.org/bob/channel-elements",
        "details": {...}
      },
      "implementation": {
        "name": "Joe's ChannelElement Server",
        "logo": "https://example.org/joe/channel-elements/logo.png",
        "homepage": "https://example.org/joe/channel-elements",
        "version": "0.0.1",
        "details": {...}
      }
    }

The **protocolVersion** tells the client which version of the Channel Elements Service specification it supports.  This version will change as the client-server specification evolves.  After this version reaches "1.0.0", updates with the same major version should be backward compatible with others using the same major version.

The **provider** includes information about the service provider.  

The **implementation** includes information about the implementation of the code being used by the server.  This is optional, but for open providers makes it clear what code they are using to provide their services.  We hope to see that the implementation homepage points to a GitHub project.