When a client has a socket open to a service provider, the service provider will send [control messages](./Control-Channel-Messages) to the client that are notifications about things the client should be aware of.

## Join Notifications

A **join-notify** control message is sent when any other client joins a channel on which this client is currently active (i.e., has joined and not since left):

    {
      "type": "join-notify",
      "details": {
        "channelId": "36f8ad53-a09e-47c5-9067-4cbaca98a2fc",
        "participantId": "c86d9459-9f3d-46da-a0df-fdef6a1a5b43",
        "participantCode": 23,
        "participantDetails": {...}
      }
    }

The **channelId** tells the client which of the channels has a new participant.

The **participantId** is the permanent identifier for this member of the channel.  It will correspond to the **participantId** of the member when [fetching channel information](./Fetching-information-on-a-channel).  

The **participantCode** is a temporary reference for this participant that will remain constant as long as this participant remains active.  After the participant leaves, this code will no longer be valid, and if the same member joins the channel again later, a new code will be assigned at that time.

The **participantDetails** information is whatever was provided by the participant when they [joined](./Joining-a-channel).

## Leave Notifications

A **leave-notify** control message is sent when any other client leaves a channel on which this client is currently active (i.e., has joined and not since left):

    {
      "type": "leave-notify",
      "details": {
        "channelId": "36f8ad53-a09e-47c5-9067-4cbaca98a2fc",
        "participantId": "c86d9459-9f3d-46da-a0df-fdef6a1a5b43",
        "participantCode": 23,
        "permanently": false
      }
    }

The **channelId** tells the client which of the channels is affected.

The **participantId** and **participantCode** fields identify the participant that has left.  

The **permanently** flag indicates whether the participant has left the channel permanently or temporarily.  If they have left permanently, their participantId will no longer appear in the list of members when [fetching channel information](./Fetching-information-on-a-channel).
