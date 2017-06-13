A client may have created many channels and may be a member of many more.  When a channel is created or a sharing code is used, the client receives channel information that can be used to join the channel.  And this information can be used again later (such as when a client restarts) to rejoin some or all of those channels.

Some lightweight clients may not want to hold much persistent data.  These clients can find out from a service provider about the channels that they have created and/or joined in the past.  Note, however, that a given service provider can only tell a client about their channels that that provider was hosting.  So clients still need to persist information (especially credentials) for each service provider that they have used, so that they can ask each of them about their channels on startup.  

A client can ask a service provider anytime about their channels:

    GET https://example.org/d/channels?before=1497365457000&count=50
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l

    200 OK
    {
      total: 259,      
      channels: [
        {
          channelId: "371071c6-b65a-421b-b308-24ae373212d1",
          channelUrl: "https://example.org/d/channels/371071c6-b65a-421b-b308-24ae373212d1",
          isCreator: false,
          lastActive: 1497365452000,
          details: {...}
        }, ...
      ]
    }

The URL to use to fetch the channel list comes from the **services** list returned when [registering or fetching your account](./Registration).

The **before** URL parameter asks the server to include only channels that were last active before this date (using a timestamp measured in milliseconds since Jan. 1, 1970 UTC).  If omitted, the current timestamp is used.  

The **count** URL parameter asks the server to limit the number of channels returned.  If omitted, this will default to 100.

The **total** field in the response 
