Service which provides a central gateway for applications (microservices) to push and pull data via async _events_ or continuous _streams_. It solves the issues of connection, authorization and credentials keeping. Data producers and consumers are decoupled - this helps to develop applications asychronously.

For example, you deploy an application to your RaspberryPI which measures temperature. The application then sends the data to Gateway via an _event_ of type `measurement:weather`. Another application - a cloud service - listens for new events of this specific type and processes them once they are received. 

## Technical description
The service makes use of both HTTP and WebSocket. Both protocols are supported on a single Express instance.

- HTTP server
  - listens for event input
  - listens for stream input
  - broadcasts stream output
- WebSocket server
  - keeps active connections with listeners
  - broadcasts event output

There are currently two types of data:
- Events - fired with a single message containing data (eg. temperature measurements),
- Streams - continuous stream of data (eg. video feed).

All data have a `type` property (eg. `measurement:temperature`). This custom string separates communications so they are not mixed up. When a listener connects, they will declare which types of data they wish to listen for. Gateway will then check whether they are authorized to access all of them (see [authorization](#)).

## Further reading
- Learn to [deploy and configure](https://github.com/marius321967/gateway/wiki/Deployment-&-Configuration),
- How [authentication](https://github.com/marius321967/gateway/wiki/Authentication) works,
- How [authorization](https://github.com/marius321967/gateway/wiki/Authorization) works,
- [How to use](https://github.com/marius321967/gateway/wiki/Usage).