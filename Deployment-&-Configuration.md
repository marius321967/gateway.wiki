## Deploy
You can deploy the service either as a raw Nodejs application or using a Docker image to run the container.

### Docker
Currently Gateway cannot be found in the public Docker image registry - you must compile and share the image yourself. 

## Configuration
### Auth tokens
Write the tokens you want your application to accept in the `/tokens/tokens.json` file. For the file structure specification, read [Authentication](./Authentication). Make sure the file only has the necessary permissions.

Tokens must be no less than 16 characters long, otherwise they will be ignored. 

### HTTPS
To enable, provide HTTPS_ENABLE=true environment variable to the service. Create `/certs/cert.key` and `/certs/cert.crt` files.

## Ports
### Nodejs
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