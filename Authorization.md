You can specify what types of data each client can access. There are separate _read_ and _write_ permissions.

## Basic schema clients
These clients/tokens are defined in `/tokens/tokens.json`. Client's permissions are specified in `types` property. Example:
```json
{
  "events": {
    "temperature": { "read": true, "write": true },
    "humidity": { "read": true }
  },
  "streams": {  
    "security_feed": { "read": true, "write": true }
  }
}
```