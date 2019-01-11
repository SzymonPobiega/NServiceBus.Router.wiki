The messages with `send`, `subscribe` and `unsubscribe` [intent](https://docs.particular.net/nservicebus/messaging/headers#messaging-interaction-headers-nservicebus-messageintent) are routed using a `RouteTable`. The route table is a collection of rules that are evaluated in the context of a given incoming message and, if matched, describe the action to be taken with that message. Each `RouteTable` entry consists of:

 * destination filter
 * outgoing interface
 * designated gateway

The destination filter takes the incoming interface and the destination endpoint/site name extracted from the incoming message and returns `bool` if that destination matches a given entry.

If the entry matches the destination then the outgoing interface and designated gateway are used to route the message.

### Designated gateway

Sometimes the message cannot be routed directly to the destination endpoint -- it has to go through another router. In these cases the route table entry contains the `designated gateway` property pointing to the next router. The message is routed to that router with the `NServiceBus.Bridge.DestinationEndpoint` header containing the ultimate destination endpoint.