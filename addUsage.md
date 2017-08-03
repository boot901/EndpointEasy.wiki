# addUsage
addUsage is a method that allows Nservicebus to declare what its enpoint configuration is using.

## different ways of use
1. can be used to just create usages e.g.
    `addUsage<JsonSerializer,RabbitMQTransport,InMemoryPersistance>(ref endpointconfig,"host=localhost")` will add the usages in the generic parameters and will add it to endpointconfig with a connection string of 'host=localhost'
2. can be used to also set vars for the usages you will just have to add more references.
3. can be used with databus and container, but will need all other generics