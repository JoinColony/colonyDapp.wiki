## What is an orbit data store?

We can define orbit stores as essentially "a stream of events".  We can also say that different store types below are all a kind of projection based on the same structure:

- key-value
- counter
- document
- feed
- event log

Internally, they all use an event log structure (oplog) based on a G-Set implementation (https://hal.inria.fr/inria-00555588 page 21) which is a CRDT.

So in practice, we have a collection of operations that is our application state and every peer will eventually converge to the same state once the system is  "idle" i.e: once every operation has been broadcasted.

## The Dark Side of Event Sourcing: Managing Data Conversion

This [paper](http://files.movereem.nl/2017saner-eventsourcing.pdf) gives us a list of upgrade techniques and operations (pictures at the footer). Despite the fact  those were originally conceived with distributed systems in mind, we might still  use them as inspiration.

In the paper, there's an interesting quote:
> (...) the direction of the impact is different with schema-less stores and implicit schemas. The change originates in the application holding the implicit schema and impacts the data in the schema- less store.

It also concludes saying:
> (...) schema changes can be implemented by upgrading the projection, and not the event store.

Two things that come up to my mind:

1. We cannot use the "blue-green" approach or anything similar. We don't hold the data anymore. Users does. So how do we change data? Well we could write a script and ask our users to execute it in their browser but it would be both inelegant  and just hideous in terms of user experience and user education with regards to security.

2. Data modeling: what if we use the orbit store to keep track of events and do projections from it to give them what they wanna see?

## Upgrade techniques:

![image](https://user-images.githubusercontent.com/1891013/36747528-22d555d8-1bed-11e8-8fdc-1e3e51c5e6b4.png)

> **NOTE**: Deployment / data upgrade strategies are out of scope here

### Multiple versions

Here the app must always support every different event version. So we might have: ADD_TASK v1 and v2.

### Upcasting

A separate component in a layer between the store and our app that will convert events to the latest version. So, differently from "Multiple version", we don't need to support every event model, we just transform  events to the most  up-to-date version.

### Lazy transformation

Here we'll gradually upgrade events as needed before returning them to the app. 
It's sort like a "lazy upcaster".

### In place transformations

We read, update and write back to the store, this would need to run in some kind of worker. Difficult to know when we're done though, how do we know we got all updates and we have all the data that has been written to the store? Hard or impossible to do without synchronization.

### Copy and transformation

We copy all the data to a separate store and rebuild it completely before switching from the original store to the new one. Copying the data and creating a separate store might be fine but this suffers from the same problem as the previous technique – it would be ok though using something like "blue-green" upgrades for a distributed system but how to do that for decentralized systems?

## Upgrade operations:

![image](https://user-images.githubusercontent.com/1891013/36747904-378c9f80-1bee-11e8-8fef-957f99b84eae.png)

## So, what is the best choice?

Since we don't own the data and, obviously, we can't rely on serializability to  run migrations, we should go for one of the options that doesn't require us to  previously know the the state.

Also, since the store per se doesn't enforces an schema, the application will eventually have to do that. So making sure events are in order, becomes a  responsibility of the app too.

## Designing for it

One idea we can explore, is to separate stores into an event log and a projection store that is held only locally and can be rebuilt by replaying events (ES/CQRS). 

This way we can separate migrations into 2 different types: 
- Event migrations: changes the event log (either by updating it or by adding events)
- Projection migrations: discard and rebuilt the projection replaying events

Worth mentioning as well that there are ppl who advocates for immutability. So we **never modify** the event log but always **add events** to it that will reflect the change that needs to be done.


(Taken from https://github.com/JoinColony/orbit-poc/issues/36)