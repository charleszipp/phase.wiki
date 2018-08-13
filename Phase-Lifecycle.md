Phase essentially operates as a stateful actor within a system. Before any commands or queries can be executed, phase must first be occupied by a tenant. Once occupied, the commands and queries will be tenant context aware and be able to provide tenant isolation.

Occupy/Vacate is not something that should be performed in a stateless api/service on a per request basis. This is intended to be used within a stateful object that is started under a given context and serve mulitiple requests under that context. Examples of this would be Virtual Actors (from Orleans and Azure Service Fabric) and Stateful Reliable Services (from Azure Service Fabric).

![](http://drive.google.com/uc?export=view&id=1ixpVTVODhoTZTiaZbMnkRrcBSu-x6yqt)

## Occupy
Occupy is primarily responsible for hydrating the in-memory state. During this process the `IEventsProvider` implementation will query for the provided tenant's events via 'GetEventsAsync`. The events are then ordered by their SequenceId and published any registered subscribers. In most cases there will be one subscriber which is the Read Model.

This process can be expensive if there are a large number of events. Therefor, the frequency at which Occcupy is run should be limited as much as possible. 

## Vacate
Vacate is responsible for removing any in-memory state. This process will dispose of any stateful objects; which are marked with `IVolatileState`. Aggregates and Read Models are examples of objects that should implement IVolatileState. Vacate will also remove any references to the tenant originally provided during Occupy.

The goal is for the Phase instance to be void of any tenant knowledge (i.e. Vacant) after vacate completes.

