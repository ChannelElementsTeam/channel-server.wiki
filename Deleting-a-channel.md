There is no requirement to ever delete a channel.  However, there are cases when a channel creator may want to delete that channel.  One example would be when the service provider limits how many channels a user is allowed to have at one time -- especially in regard to overall usage limits (incorporating the rate limits of all channels for example).

Assuming that a user does want to delete a channel, this is done by sending a DELETE request to the channelUrl (which came from the create-channel reply or when fetching a channel):

    DELETE https://example.org/d/channels/8d40529a-0c3d-43c6-9869-0e056ff3a3a4
    Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l

    200 OK
    {
      "channelId": "8d40529a-0c3d-43c6-9869-0e056ff3a3a4"
    }

Only the creator of a channel is permitted to delete it.

The server will respond with the **channelId** that has been deleted.  If there are any active participants on the channel, the server will notify each of them accordingly:

    {
      "type": "channel-deleted",
      "details": {
        "channelId": "8d40529a-0c3d-43c6-9869-0e056ff3a3a4"
      }
    }

Note that there may be a short delay after deleting a channel before the server notifies active participants and may continue to deliver messages until this happens.