First, [deploy and configure](https://github.com/marius321967/gateway/wiki/Deployment-&-Configuration) the service.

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

### Notes
_Do not forget to document what types of data your projects produce and consume and how each type of data is structured, as Gateway does not provide a way to formally describe this._