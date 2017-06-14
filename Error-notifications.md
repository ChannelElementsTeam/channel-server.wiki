If the server detects that the client is misbehaving in some way, it would be frustrating if the server simply ignores or drops the offending messages, or closes the channel without explanation.  To help the client, the server can send an **error** control message when such an event occurs.

    {
      "requestId": "56",
      "type": "error",
      "details": {
        "statusCode": 404,
        "errorMessage": "No such channel"
      }
    }

In this example, the **requestId** is used when this error is related to a request that the client just sent, in which case, this is the same requestId in the corresponding request message.  If the error is unrelated to a specific request from the client, then the **requestId** field will be absent.

The **statusCode** borrows from the [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) and attempts to provide an error that may be actionable by the client.  

The **errorMessage** is a printable description of the error, whose main aim is to assist with troubleshooting.