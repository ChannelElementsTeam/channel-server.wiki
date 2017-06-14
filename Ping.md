The communication between client and server is over websockets.  There are many failure modes, and it is important that both client and server find out promptly when a failure has occurred.  

To detect these failures, a **ping** control message is sent periodically by the server to the client.  This request and reply are standard [control channel messages](./Control-Channel-Messages).

The client is expected to respond immediately with a **ping-reply** whenever it receives a ping.  Note that this ping mechanism is not to be confused with the low-level ping protocol that is supported on some implementations of websockets.  This service-layer ping/reply mechanism also detects failures at the service layer and not just the transport layer.

The server sends a ping:

    {
      "requestId": "p24",
      "type": "ping",
      "details": {
        "interval": 30000
      }
    }

And the client responds: 

    {
      "requestId": "p24",
      "type": "ping-reply",
      "details": {}
    }

The client must reply to each ping with a reply containing the same **requestId** and with a type of **ping-reply**.

The **interval** field in the **ping** request tells the client the planned interval (in milliseconds) between successive ping requests from the server.  If the client does not receive the next **ping** request from the server within twice this interval following the last ping, it can assume that there is a failure and should drop and try to re-establish the socket.

Likewise, if the server does not receive a **ping-reply** promptly following the ping request (typically within 15 seconds), the server can assume that there is a failure and should drop the socket.  It can assume that the client will reconnect.

After a failure, the new socket is established according to the normal specifications.  In particular, the client should first [fetch the channel information](./Fetching-information-on-a-channel) again to determine the appropriate transportUrl to use.  It should **not** assume that the transportUrl has remained the same.

The server should respond promptly to a **ping** request from a client with a **ping-reply** as described above.  However, it is not recommended that clients do this periodically as the periodic server pings should be sufficient for both sides to detect failures.  For this reason, the **interval** field in the **ping** details is meaningless when the ping is initiated by the client.