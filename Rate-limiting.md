When a channel is created, the client specifies options that describe the characteristics desired of that channel.  The server may accept or reject those options.  If the client does not specify some of the options, the server will include its assigned options in the reply.

Some of these options are intended to restrict the traffic on the channel in certain ways such as total data rate and message rate.  If these rates are exceeded, the server is permitted to discard messages.  But because these channels otherwise exhibit guaranteed end-to-end delivery (because websockets are built on top of TCP sockets), it is important for the client to know if and when some of its messages are being discarded.  

Therefore in these cases, the server will send a **rate-limit** notification control message to the client whose messages are being dropped:

    {
      "type": "rate-limit",
      "details": {
        "channelId": "807b34f3-4400-466e-ae4f-53c432f39719",
        "options": {
          "maxDataRate": 65535
        }
      }
    }

The **channelId** indicates the channel that is being affected by the rate limit.  The client can assume that one or more of the messages carried on this channel have been dropped or are at risk of being dropped.

The **options** provide information about why the rate limiting is occurring.  This may include one or more of the options agreed to in the [create-channel reply](./Creating-a-new-channel).

Note that this notification will not be sent for every message being dropped.  It is an indication of a condition, and the server may send it periodically while that condition persists.