You have created a channel.  Now you'd like someone else to start using that channel with you.  Alternatively, you are a member of a channel and want to invite someone else to join in as well.  How does that work?

You will ask your client for a share code for a channel.  Your client does this as follows.

Your client will ask the appropriate server for a share code using the sharingUrl from the corresponding provider information (returned when registering for example):

    POST /d/share
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l
    {
      "channelId": "d37dcecd-5d86-4163-9dbf-6760e64aaab5",
      "details": {...}
    }

    200 OK
    {
      "shareCode": "https://example.org/d/invitation/3YfUU2f" 
    }

The POST body is JSON-encoded, identifies the **channelId** of the channel to be shared, and contains optional **details** that will be made available to the sharing recipient when they use the share code.

The response contains a **shareCode** which your client will display for you to use however you wish.  You could email this shareCode to a friend, send it to others in another Braid channel, or even post it on a webpage.  Anyone who has that shareCode will be granted access to the channel.  Note that there are security overlay protocols that can be used to restrict access to channels, but that is opaque to the Braid server involved.  For example, the details may include public keys and the content may be encrypted end-to-end so that all communications remains completely secure.  

Once a recipient has it, they can [use a share code](./Using-a-share-code).