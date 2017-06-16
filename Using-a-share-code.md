Suppose someone [sends you a ChannelElements share code](./Sharing-a-channel), inviting you to join a channel.  What do you do with it?

You use any ChannelElements-compatible client to use this share code.  Once you have it, you can paste it into your client where it gives you the ability to use a share code.

The share code itself is a URL with the https scheme.  If that URL is pasted into a browser address bar, what will happen?  That answer is that the service provider will respond with a webpage telling the user what this is, and what they need to do next.  They can recommend a specific ChannelElements client, but should make sure that users know that they are free to use any client they want.  And the share code should be repeated on this page in a way that makes it as easy as possible for a user to copy the share code onto their clipboard so that they can then paste it into their client.  

When you paste the share code into your client, here is what will happen:

Your client will fetch the information at that URL, except that it will include an HTTP header to tell the server that it wants JSON-encoding of the response.  For example:

    GET https://example.org/d/invitation/3YfUU2f
    Accept: application/json

    202 OK
    {
      "providerUrl": "https://example.org/channel-elements.json",
      "registrationUrl": "https://example.org/d/register",
      "acceptChannelUrl": "https://example.org/d/join",
      "details": {...}
    }

Notice that no credentials have been provided when you fetch this share code.  That's because you don't really know which provider is handling it.  

The information returned includes the **registrationUrl**, **providerUrl**, and a **acceptChannelUrl**.  The first two tell you about the provider hosting the channel and how to register with it, if you haven't already.  The latter is the URL to actually become a member of the channel.

Once the client has the appropriate credentials, it is ready to [accept the invitation](./Accept-an-invitation).