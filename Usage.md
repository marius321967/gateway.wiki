Your project should document the types of events that are passed through this service and what format of data they contain.

### How to fire events?
Send HTTP `POST /event` to the listen server with body:
```
{
    "event": "<type of event>",
    "data": ...
}
```

Include relevant data that you want the listener to receive. Include _Authorization_ header with credentials (see below).

Server should respond with:
```json 
{ "code": "OK" }
```

Possible error codes:
- `INVALID_BODY` (400)
- `UNAUTHENTICATED` (403)
- `AUTH_UNRECOGNIZED_SCHEME` (403)

### How to listen for events?
Connect via WebSocket to the broadcast server. Then send initialization message:
```json
{
  "authentication": "<credentials>",
  "events": [
    "<type of event to listen to>",
    "<another type of event to listen to>"
  ]
}
```

`events` contains types you want to listen to. The server will respond:
```json
{
  "type": "init",
  "code": "OK"
}
```

Possible error codes:
- `INVALID_SYNTAX`
- `INVALID_EVENTS_MISSING`
- `AUTH_UNRECOGNIZED_SCHEME`
- `UNAUTHENTICATED`

Now when an event is fired, you will receive a message:
```
{
  "type": "event",
  "event": "<type of event>",
  "data": ...
}
```