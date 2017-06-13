Suppose someone sends you a ChannelElements share code, inviting you to join a channel.  What do you do with it?

The first thing you need is a ChannelElements client.  If we are successful you may have many to choose from.  Some might be web applications that you reach in your browser.  Others may be native apps on your laptop or phone.  In any case, each client will have a place where you can enter the share code you have received.  Here's what happens when you enter that share code.  

A ChannelElements share code is a URL.  Your client will fetch the information at that URL.  For example:

    GET https://example.org/d/invitation/3YfUU2f

    200 OK
    {
      "registrationUrl": "https://example.org/d/register",
      "channelId": "78de0cce-9305-487e-948e-0808e2c71c1c",
      "channelUrl": "/d/channels/78de0cce-9305-487e-948e-0808e2c71c1c",
      "details": {...}
    }

The **registrationUrl** field identifies the service provider hosting the channel.  Your client will check to see if it already has registered an account at that URL.  If so, it will have credentials stored for that provider.  If not, it will use this URL to [register for a new account](./Registration).

The **channelId** field is the permanent identifier for the channel.  This will help your client recognize whether it is already a member of this channel.

The **channelUrl** field tells your client where to go for more information about the channel, but can only be accessed with credentials returned from registration.

The **details** field contains additional information provided when the channel was shared.  This is opaque to the service provider.

Using credentials provided through registration (now or previously), your client now accesses the channel information:

Your client will then [fetch the channel details](./Fetching-information-on-a-channel) using the **channelUrl**.
    
Having fetched the channel details, your client will open a websocket to the **transportUrl** if it didn't already have one open.  Note that credentials are required (based on registration) to connect to the websocket.  This uses Basic Authentication -- meaning that the credentials must be used to create an Authorization header -- just like using other REST services.

With the websocket open, your client is now able to take the last step to join the channel by sending a [**join**](./Joining-a-channel) message.  If appropriate, your client may also fetch some or all of the history for the channel.