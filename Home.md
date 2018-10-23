Service which provides a central gateway for applications (microservices) to push and pull data via async _events_ or continuous _streams_. It solves the issues of active listening, authorization and credentials keeping. Data producers and consumers are decoupled - this helps to develop applications asychronously. Messages are exchanged in JSON format.

For example, you deploy an application to your RaspberryPI which measures temperature. The application then sends the data to Gateway via an _event_ of type `measurement:weather`. Another application - a cloud service - listens for new events of this specific type and processes them once they are received. 

## Technical description
The service makes use of both HTTP and WebSocket. 

- HTTP server
  - accepts incoming events
  - accepts incoming streams
  - broadcasts streams
- WebSocket server
  - keeps active connections with listeners
  - broadcasts events
  - notifies listeners about new streams

There are two data categories:
- Events - fired with a single message which contains data (eg. temperature measurements),
- Streams - continuous stream of data (eg. video feed).

All data have a `type` property (eg. `measurement:temperature`). This is the custom string that separates communications so they are not mixed up. When a listener connects, they will declare which types of data in which categories they wish to listen for. Gateway will then check whether the listener is authorized to access them (see [authorization](#)).

## Further reading
- [How to use (API)](https://github.com/marius321967/gateway/wiki/Usage)
- [Deploy and configure the service](https://github.com/marius321967/gateway/wiki/Deployment-&-Configuration)
- How [authentication](https://github.com/marius321967/gateway/wiki/Authentication) works
- How [authorization](https://github.com/marius321967/gateway/wiki/Authorization) works