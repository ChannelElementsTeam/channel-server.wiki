You received a [share code](./Using-a-share-code) that your client fetched.  If you want to accept that invitation, your client will register with the appropriate service provider.  Then your client will accept the invitation using the joinChannelUrl in the response received when fetching the share code, using the credentials for that service provider.

    POST https://example.org/d/accept
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l
    {
      "invitationId": "01d4c0ab-b4e4-4264-b2ae-e83b10c32bf6",
      "details": {...}
    }

    200 OK
    {...}

The **invitationId** is returned in the response when the share code is fetched.

The **details** provide any identification information that this user wants to use on this channel.

The response, if successful, will be the full current information about the channel, exactly as it would be returned when [creating a channel](./Creating-a-new-channel) or when [fetching information on a channel](./Fetching-information-on-a-channel). 

At this point, your client is ready to [join the channel](./Joining-a-channel) in order to start communicating.
    