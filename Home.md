The project seeks to provide a central gateway for your IoT applications (microservices) to push and pull data. This helps when creating new applications that make use of your data - because you have solved how data is exchanged.

For example, you deploy an application to your RaspberryPI which measures temperature. The application then sends the data to the gateway. Another application - a cloud service - is listening for measurements to be uploaded and saves a record in the database. This data can then be used for analytics. There may be yet another desktop application which displays the current temperature on the screen - the number of listeners is not limited.

## Technical
The service is split into two servers:
- An HTTP server listens for input (_listen_ server),
- A WebSocket server keeps active connections with listeners and forwards data to them (_broadcast_ server).

There are currently two types of data:
- Events - fired with a single message containing data,
- Streams - continuous stream of data in a keep-alive connection.

The rest of how your applications communicate is up to you. All types of data have a `type` property. This custom string separates communications so they are not mixed up. When an listener connects, they will declare which types of data they wish to listen for. Whether they are allowed to is another question (see [authorization](#)).

## Authentication
Send authentication credentials: `<scheme> <token>`

Currently, only 'Basic' authentication is supported. This works by storing authorized tokens in a file.

## Configuration
### Auth tokens
Write tokens you want to accept in `/tokens/tokens` file. Make sure the file has only necessary permissions.

Tokens must be no less than 16 characters long, otherwise they will be ignored. 

### HTTPS
To enable, provide HTTPS_ENABLE=true environment variable to the service. Create `/certs/cert.key` and `/certs/cert.crt` files.

## Ports
- listen - 8080,
- broadcast - 8081.

### Docker
- production - 11000 and 11001,
- development - 12000 and 12001.

## Development
1. `npm install`
1. Configure
1. `npm start` (or `npm run docker` or `npm run dockerd` for background)

To run unit tests: `npm test`. _Note: authentication services are currently not tested._

## Possible expansions
The project may benefit from additional authentication schemes (e.g. expirable Bearer tokens) and authorization via roles.