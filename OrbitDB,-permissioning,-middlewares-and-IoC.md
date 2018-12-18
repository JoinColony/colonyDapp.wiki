Laurent's Gist on OrbitDB Permissions for posterity.

-----


The idea of [dogfooding](https://github.com/orbitdb/orbit-db/issues/292) for permissions
would be perfect to deal with external systems.

One limitation I see is that it limits us to using orbitdb-backed approach, which might
not be as fine grained as we'd like to.

For example, we would like to:
- let a user write to a store if, and only if, they own it according to on-chain information,
- let a user edit a kvstore value if, and only if, they own the key (it's their public ethereum address). To build decentralized catalogs.

A simple approach would be to let app developpers customize the `create entry` and the `validate entry` operations:

*Could orbitdb implement an inversion of control / middleware approach to let us define different permission protocols?*


the IPFS manifest and the (wip) store approaches would be provided as default middlewares.
We would be able to define access control specific to our needs & combine them.

Auth-related code would be refactored out of orbitdb ipfs-logs to separate concerns more clearly:

```
- IPFS: store & Exchange Data
- Orbit Log: update & merge operations
- Access Middleware: add auth info to updates & validate their permissions.
```


The access middleware would look something like:
```
interface AccessMiddleware:
  isWriteAllowed: (entry) => bool
  - Accept or reject entries
  
  decorateEntry: (entry) => entry
  - Update an entry payload with permission informations
  
```

A few practical examples:

Scenario: Allow everything.

```javascript
class AccessControllerAllowAll {
  this.isWriteAllowed = async (entry) => true
  this.decorateEntry = async (entry) => entry
}
```


Scenario: Allow based on ipfs manifest:

```javascript
class AccessControllerIPFSManifest {
  constructor(key, ipfs, manifestAddress) {
    this.keyStore = keyStore;
    this.manifest = await loadManifest(ipfs, manifestAddress)
  }
  
  async isWriteAllowed(entry) {
    if (!this.keyStore.verify(entry, entry.signature) === entry.key) {
      return false; // wrong signature
    }
    
    // manifest allows this key
    return (this.manifest.writes.include('*') || this.manifest.writes.include(entry.key));
  }
  
  async decorateEntry(entry) {
    entry.key = this.keyStore.publicKey;
    entry.signature = this.keyStore.sign(entry);
  }
}
```


Scenario: Allow writes depending on roles defined on chain.

```javascript
class AccessControllerAllowFromBlockchain {
  async isWriteAllowed(entry) {
    if (!(await myBlockchainAPI.isUserAdmin(entry.key))) {
      return false;
    }
    
    return this.keyStore.verify(entry, entry.signature) === entry.key;
  }
  
  decorateEntry: (entry) => {
    entry.key = this.keyStore.publicKey;
    entry.signature = this.keyStore.sign(entry);
    return entry;
}
```

Scenario: We want roles defined on-chain: "I'm the owner of a Colony", "I'm the owner of a user ID".
AND we want users to be able to change devices.
We don't want to have them sign every orbitdb update with their hardware / metamask wallet.

For this we'd need to verify that a payload was signed by a key (`localKey`)
and that this `localKey` is owned by the owner of an ethereum address (`globalKey`).

```javascript
const AccessControllerWithChildKeys {
  constructor(rootKeyStore) {
    this.localKeyStore = generateKeyPairs();
    this.localKeySignature = rootKeyStore.sign(this.childKeyStore.publicKey); // happens once
  }
  
  async isWriteAllowed(entry) {
    // Check the payload was signed by a given local key
    const verified = this.localKeyStore.verify(entry, entry.signature) === entry.key;
    
    if (!verified) {
      return false;
    }
    
    // Check that the local key was signed by the owner of a ressource on chain
    const globalKey = this.keyStore.verify(entry.key, entry.rootSignature);
    return (await myBlockchainAPI.isUserAdmin(globalKey))
  }
  
  async decorateEntry(entry) {
    entry.key = this.keyStore.publicKey;
    entry.signature = this.localKeyStore.sign(entry);
    entry.rootSignature = this.localKeySignature;
    return entry;
  }
}
```

We'd pass a controller, either as an instance, or as a factory (that takes `this.ipfs` and other parameters).

```javascript
function myStore() {
  const accessController = new AccessControllerWithChildKeys(rootKeyStore);
  const store = orbitdb.kvstore({accessController});
}
```

This would let us:
- define much finer authentication protocols
  - Depend on external resources,
  - Accept updates on specific messages. For example, a user can update a kvstore's `key, value`, if and only if, they own the rights to the `key`.
- combine different key stores & access controller.

Limitations:
- Key Revokation: 
  - We'll need a way to signal orbit a key has been revoked and when, so that a store can trim unauthorized edits.
  - This could be implemented by providing a `revokeAt(key, time)` to the Access Controller. On change the user can call this and trigger an orbitdb trimming process.
  
  
Code change (WIP):

- ipfs-log would become simpler, we get rid of keys managements, and use inversion of control.
  - https://github.com/lsenta/ipfs-log/pull/1/files
- orbitdb-store forward the access controller
  - https://github.com/lsenta/orbit-db-store/pull/1/files
- orbitdb forward the access controller or create a default one
  - https://github.com/lsenta/orbit-db/pull/1/files