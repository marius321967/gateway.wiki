The service provides a central gateway for your IoT applications (microservices) to push and pull data. Data producers and consumers are decoupled. Producers do not know whether a consumer is listening on the other end. Likewise, a consumer is not sure whether it will receive any data - it just listens. This helps when creating new applications that make use of data - because you have solved how data is exchanged.

For example, you deploy an application to your RaspberryPI which measures temperature. The application then sends the data to the gateway. Another application - a cloud service - is listening for measurements to be uploaded and saves a record in the database. This data can then be used for analytics. There may be yet another desktop application which displays the current temperature on the screen - the number of listeners is not limited.

## Technical
The service is split into two servers:
- An HTTP server listens for input (_listen_ server),
- A WebSocket server keeps active connections with listeners and forwards data to them (_broadcast_ server).

There are currently two types of data:
- Events - fired with a single message containing data,
- Streams - continuous stream of data in a keep-alive connection.

The rest of how your applications communicate is up to you. All data have a `type` property. This custom string separates communications so they are not mixed up. When a listener connects, they will declare which types of data they wish to listen for. Whether they are allowed to is another question (see [authorization](#)).

## Further reading
- Learn to [deploy and configure](https://github.com/marius321967/gateway/wiki/Deployment-&-Configuration),
- How [authentication](https://github.com/marius321967/gateway/wiki/Authentication) works,
- How [authorization](https://github.com/marius321967/gateway/wiki/Authorization) works,
- [How to use](https://github.com/marius321967/gateway/wiki/Usage).