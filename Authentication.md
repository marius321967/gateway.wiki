All interactions with Gateway require the client to be authenticated. There may be multiple ways to authenticate, so you must also provide the authentication scheme when sending the token. Wherever you are asked for _credentials_, provide them like this: `<scheme> <token>`

Currently, only 'Basic' scheme is supported. This uses static authentication tokens associated with users.

## _Basic_ schema
Client uses static tokens that don't change. Tokens are stored with the Gateway server in `/tokens/tokens.json`. Each key is the authentication token and the object represents details about the client. Example of the full file:
```json
{
    "xyz": {
        "name": "Client 1",
        "types": {
            "events": {
                "temperature": { "read": true, "write": true },
                "humidity": { "read": true }
            },
            "streams": {  
                "security_feed": {"read": true, "write": true}
            }
        }
    }
}
```

Each client has their specific permissions. They are documented in [Authorization](../Authorization).