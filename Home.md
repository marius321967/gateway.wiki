The service provides a central gateway for your IoT applications (microservices) to push and pull data. Data producers and consumers are decoupled. This helps when creating new applications that make use of data - because you have solved how data is exchanged.

For example, you deploy an application to your RaspberryPI which measures temperature. The application then sends the data to the gateway. Another application - a cloud service - listens for new measurements and processes them. 

## Technical
The service is split into two servers:
- An HTTP server
  - listens for event input
  - listens for stream input
  - broadcasts stream output
- A WebSocket server
  - keeps active connections with listeners
  - broadcasts event output

There are currently two types of data:
- Events - fired with a single message containing data (eg. temperature measurements),
- Streams - continuous stream of data (eg. video feed).

The rest of how your applications communicate is up to you. All data have a `type` property. This custom string separates communications so they are not mixed up. When a listener connects, they will declare which types of data they wish to listen for. Whether they are allowed to is another question (see [authorization](#)).

## Further reading
- Learn to [deploy and configure](https://github.com/marius321967/gateway/wiki/Deployment-&-Configuration),
- How [authentication](https://github.com/marius321967/gateway/wiki/Authentication) works,
- How [authorization](https://github.com/marius321967/gateway/wiki/Authorization) works,
- [How to use](https://github.com/marius321967/gateway/wiki/Usage).