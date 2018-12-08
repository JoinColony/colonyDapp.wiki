## How much data does OrbitDB keep in the browser now?

Orbit uses `indexedDB` (or `leveldb` running on node) to store everything it needs. It doesn't keep all the data locally, what we have is a pointer to the latest head (`_localHeads`). It doesn't store the whole database serialized i.e: all the entries present in the database. It is just a pointer to the latest state.

### How does our writes get propagated to other peers?

When we open a store, we immediately subscribe to a pubsub room using the current store address as the topic. The same is true for every other peer (how pubsub works is a little bit out of scope here). Every time we modify the database, a new entry is added to the log (https://github.com/orbitdb/orbit-db-store/blob/master/src/Store.js#L406), that last entry then becomes the HEAD (just like git). That hash is then published via pubsub so everyone gets the update.

### How does updates from other peers are received?

After we subscribe to a pubsub room, we'll receive messages every time an update is published. That update is then processed by the store and become our `_remoteHeads` (https://github.com/orbitdb/orbit-db-store/blob/master/src/Store.js#L248), the remote data is then merged with the current state.

> **NOTE**: Actually, orbit-db's keystore currently uses `localStorage` to store user's public and private key. This has to change so we can use ethereum accounts instead.

### Local (`_localHeads`)

A pointer to the current oplog state.

```json
[
  {
    "hash": "QmW1ojxUg1w8qEbvxqoTECBtSgGvTtVE6H1nYmXtrvwcgh",
    "id": "default",
    // Current head 👇
    "payload": {
      "op": "PUT",
      "key": "By57h-0PM",
      "value": {
        "_id": "By57h-0PM",
        "title": "New board",
        "createdBy": "abc",
        "columns": [
          {
            "_id": "HkkNhZCwf",
            "title": "Column 1",
            "tasks": [],
            "createdBy": "abc",
            "createdAt": 1519422502778,
            "updatedAt": 1519422502778
          },
          {
            "_id": "ryMEnbRPM",
            "title": "Column 2",
            "tasks": [],
            "createdBy": "abc",
            "createdAt": 1519422505639,
            "updatedAt": 1519422505639
          },
          {
            "_id": "HkVV3bRDf",
            "title": "Column 3",
            "tasks": [],
            "createdBy": "abc",
            "createdAt": 1519422507902,
            "updatedAt": 1519422507902
          },
          {
            "_id": "SyvpabAwz",
            "title": "Another column",
            "tasks": [],
            "createdBy": "abc",
            "createdAt": 1519422911305,
            "updatedAt": 1519422911305
          }
        ],
        "members": [
          "abc"
        ],
        "admins": [
          "abc"
        ],
        "createdAt": 1519422497754,
        "updatedAt": 1519422497754
      }
    },
    // Other entries 👇
    "next": [
      "QmXjJhXPFLKXhGPaFspmaR62VqNYhi3GuVUUFiyxYeSfMV",
      "QmYLib4VaJeFJYmEHLmSFmvq8GQjzgvdFvorqqp3uhyNas",
      "QmWA1rULPewHK4Mt6UzSsL8WKMvfpGVua5izzR3yg7ES2v",
      "QmPTYD3nj2UZpSkQdLTzs7gmBcfQhmRKcwNTKBfLJgSbiZ"
    ],
    "v": 0,
    "clock": {
      "id": "default",
      "time": 5
    },
    // Public key and signature 👇
    "sig": "3044022067e34d3d27a53f79c426534470330186f2116c7923e6d8cc6c6d2db9b732f1e9022076f07790cfe81d0a1d2af90af65ed295564bec0a0c5303ef51b53a769eae99e3",
    "key": "04a8a03c1601ad709ad3f75530b9c6f66e790996610b8cbc3049d8b7fc9cad52f0ab6f188eeb6915e03ab211ccfffc97273acdf7d001f0445f130f563182b40563"
  }
]
```

### Remote (`_remoteHeads`)
A pointer to the remote oplog state, I looks exactly the same as  `_localHeads`
but it comes from updates received via pubsub.

 ```js
 async _onMessage (address, heads) {
     const store = this.stores[address]
     try {
       logger.debug(`Received ${heads.length} heads for '${address}':\n`, JSON.stringify(heads.map(e => e.hash), null, 2))
       await store.sync(heads) // 👈
     } catch (e) {
       logger.error(e)
     }
   }
```

Example of different pointers:

#### Local head
```json
[
  {
    "hash": "QmP2fuLVhodyL9tCYXUTmi1kCjQYeWqbyqgqVxRFBxaYEf",
    "id": "default",
    "payload": {
      "op": "PUT",
      "key": "rJU6rPCDG",
      "value": {
        "_id": "rJU6rPCDG",
        "title": "Remote tag 2 from canary",
        "createdBy": "abc",
        "createdAt": 1519445438422,
        "updatedAt": 1519445438422
      }
    },
    "next": [
      "QmbK3yLxRt2wLdTiF7mHea7NS89MgQmKaoNrBLgzftjK8t",
      "Qma2CdBc5o2MGgWXwCLrqd4VePEajFr4YYAWYhXfyU5B27",
      "QmaKJj2y3Nk2R9YvpoREumi6x6aDzXQWVWk4rycg7yBR2u",
      "QmdqsA3XLubJsh1LbWEC9Kic5b9ur6pw74a7huXMNWniMj"
    ],
    "v": 0,
    "clock": {
      "id": "default",
      "time": 5
    },
    "sig": "304402207ff299db4e44ccdeff659641f325cb11f0d64c3796e38cc314e1020e9a7ffcd102205f2e19e5ef80e51cb4913850efa00686d2bf449d7d295f03aa4096ea7a8ab308",
    "key": "044d7b765fb55c15208b7bc43249a8cfb96218c7282f74e8ae75c9ff2375a0523788aba7ca751f46b01942d3ae926a6dadfdc438deccb8e71a00574dc8b1e20fcb"
  }
]
```

#### Remote head:
```json
[
  {
    "hash": "QmUTuLL4WGP4gjoCiAfR6Jmk3pSp5mbtnyizqXnPFu4ALg",
    "id": "default",
    "payload": {
      "op": "PUT",
      "key": "SJk9PPRvM",
      "value": {
        "_id": "SJk9PPRvM",
        "title": "Official chrome tag",
        "createdBy": "abc",
        "createdAt": 1519445895148,
        "updatedAt": 1519445895148
      }
    },
    "next": [
      // We can see the localHead hash here 👇
      "QmP2fuLVhodyL9tCYXUTmi1kCjQYeWqbyqgqVxRFBxaYEf",
      "QmbK3yLxRt2wLdTiF7mHea7NS89MgQmKaoNrBLgzftjK8t",
      "Qma2CdBc5o2MGgWXwCLrqd4VePEajFr4YYAWYhXfyU5B27",
      "QmaKJj2y3Nk2R9YvpoREumi6x6aDzXQWVWk4rycg7yBR2u",
      "QmdqsA3XLubJsh1LbWEC9Kic5b9ur6pw74a7huXMNWniMj"
    ],
    "v": 0,
    "clock": {
      "id": "default",
      "time": 6
    },
    "sig": "3044022067e34d3d27a53f79c426534470330186f2116c7923e6d8cc6c6d2db9b732f1e9022076f07790cfe81d0a1d2af90af65ed295564bec0a0c5303ef51b53a769eae99e3",
    "key": "04a8a03c1601ad709ad3f75530b9c6f66e790996610b8cbc3049d8b7fc9cad52f0ab6f188eeb6915e03ab211ccfffc97273acdf7d001f0445f130f563182b40563"
  }
]
```

We can notice that only the latest operation is kept, previous operations are stored as ipfs hashes under the `next` property. They are gradually loaded to an in-memory index when the store is completely loaded (https://github.com/orbitdb/orbit-db-store/blob/master/src/Store.js#L108) and (https://github.com/orbitdb/orbit-db-store/blob/master/src/Loader.js#L150).

**NOTE:** We might have a single head (remote or local) or both, it depends on the user
interaction with the database.

### Manifest
This is an object that holds essential db info: 
- name
- type
- access  controller ipfs hash. 

It can be found on indexedDB with a key like this: 
`/orbitdb/QmbjVNvc5vC7hoqV1moykff55Xb6JfdSSoRDvaZ7PMhyBF/colony.colony1.tags/_manifest`

### Snapshots

#### Pending entries to be processed by store loader (`queue`)
All unprocessed entries still pending in the store loader at the moment the snapshot is taken.

#### Snapshot object (`snapshot`)
When we use `saveSnapshot`, orbit creates a snapshot object on indexedDB. It  looks like the object below. The ipfs hash there points to an object holding a  serialized oplog that can be recreated by `loadFromSnapshot`.

```json
{
  "path": "/orbitdb/QmaehqTMVtBN6cads2jNvaJB8D2q7N6tgmmhRopPcNtS7Y/colony.colony1.boards",
  "hash": "QmSStFApJTwr8h6rp7yu8MaSRQDPiYfbvMfPR9Totw26hP",
  "size": 6147
}
```

## How does data get indexed in the browser?

Each store type has its own indexing "strategy"

- https://github.com/orbitdb/orbit-db-store/blob/master/src/Index.js (Generic)
- https://github.com/orbitdb/orbit-db-counterstore/blob/master/src/CounterIndex.js
- https://github.com/orbitdb/orbit-db-docstore/blob/master/src/DocumentIndex.js
- https://github.com/orbitdb/orbit-db-feedstore/blob/master/src/FeedIndex.js
- https://github.com/orbitdb/orbit-db-eventstore/blob/master/src/EventIndex.js
- https://github.com/orbitdb/orbit-db-kvstore/blob/master/src/KeyValueIndex.js

They all use memory to keep the indexed data though

## How much data do we want to keep in the browser? 

> "Everything. Indexes, store data, snapshots, keys!"

No, orbit's oplog is efficient but it's still susceptible to grow significantly.
We'll always have the HEAD and "next" entries. So we need to be careful with what 
we keep in the browser

> "So maybe some snapshots? Snapshots are good!"

Yeah, snapshots are actually nice to have in the browser since we can use them 
for "backups" before we do migrations or even to prevent users from losing data.

i.e: we can take a snapshot so we make sure we can revert the  store to the 
given state later.

> "How about indexes? good ol' cache?"

Sure, that's a good idea. So far, orbit keeps indexed data in-memory, which 
if we think about it looks like a cache layer so we don't need to fetch the data
again from IPFS. We could improve it a little bit though. Maybe use indexedDB to
hold indexes like WebDB does? Add a TTL to them? Nevertheless, please notice I 
said: "Nice to have".

Smaller stores with fewer writes is the goal for now and we should only load 
them all when necessary. So the "in-memory" index shouldn't be an impediment
for now.


(Taken from https://github.com/JoinColony/orbit-poc/issues/38)