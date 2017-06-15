Suppose someone [sends you a ChannelElements share code](./Sharing-a-channel), inviting you to join a channel.  What do you do with it?

The first thing you need is a ChannelElements client.  If we are successful you may have many to choose from.  Some might be web applications that you reach in your browser.  Others may be native apps on your laptop or phone.  In any case, each client will have a place where you can enter the share code you have received.  Here's what happens when you enter that share code.  

A ChannelElements share code is a URL.  Your client will fetch the information at that URL.  For example:

    GET https://example.org/d/invitation/3YfUU2f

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