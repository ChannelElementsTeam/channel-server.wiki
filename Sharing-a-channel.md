You have created a Braid channel.  Now you'd like someone else to start using that channel with you.  Alternatively, you are a member of a channel and want to invite someone else to join in as well.  How does that work?

You will ask your Braid client for a share code for a channel.  Your client does this as follows.

Your client will fetch the latest channel information using the associated channelId.  This includes, among other things, a sharingUrl.  Your client will request a new share code:

    POST /d/share/78de0cce-9305-487e-948e-0808e2c71c1c
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l
    {
      details: {...}
    }

    200 OK
    {
      "shareCode": "https://example.org/d/invitation/3YfUU2f" 
    }

The POST body is JSON-encoded and contains optional **details** that will be made available to the sharing recipient when they use the share code.

The response contains a **shareCode** which your client will display for you to use however you wish.  You could email this shareCode to a friend, send it to others in another Braid channel, or even post it on a webpage.  Anyone who has that shareCode will be granted access to the channel.  Note that there are security overlay protocols that can be used to restrict access to channels, but that is opaque to the Braid server involved.  For example, the details may include public keys and the content may be encrypted end-to-end so that all communications remains completely secure.  

Once a recipient has it, they can [use a share code](./Using-a-share-code).