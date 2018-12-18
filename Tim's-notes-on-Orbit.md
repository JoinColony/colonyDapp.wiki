
## User Stories

1.  As a user, I want to store my information and access colony information.
2.  As a user, I want to be able to change machines, and still access my profile and change boards.
3.  As a user, I want to add and remove people from boards.

## Progress on Each

- The first user story is met by the dApp-Orbit integration work (Laurent).
- The second user story depends on the pinningService and on a solution to keys.
- The third user story depends on dynamic database permissions.

The dApp-Orbit integration work involves data modeling. The implementation is
similar, at least in principle, to the PoC we've already completed. This is known territory.

The pinningService is mostly complete. It is ready to be improved through usage.

The solution to keys is WIP. We have ideas but they are not yet proven.

Dynamic database permissions has several suggested implementations, but is not
yet implemented, and there's a fair amount of work to do. This is a known
unknown.



# 1. Keys

## Keystore

-   Repo: <https://github.com/orbitdb/orbit-db-keystore>
-   State: accepts generic storage, intended to work with LocalStorage. Gen, sign, verify
-   Problem statement: This library generates a keypair for the local orbit node,
    and stores it locally. To continue to sign entries (update boards with same
    identity), a user must transfer the key to the new device.
-   Problem statement: MetaMask does not give access to keypair.
-   Problem statement: if we use Ethereum wallet keypair, user must manually sign entries.
-   [Keystore API Proposal](https://gist.github.com/thiagodelgado111/bb23c73aa1f1b79618c7c8c56e899338)
-   [Keystore API Question](https://github.com/orbitdb/orbit-db-keystore/issues/3)

- Unique username / subdomain is tied to an ethereum address. Can we tie the address to a database, or set of databases?


## IPFS-log interface to contract and DDB

-   Repo: <https://github.com/orbitdb/ipfs-log/blob/master/src/entry.js>
-   State: IPFS-log takes a keystore argument, and uses this to sign and verify entries.
-   Problem: signEntry and verifyEntry don't allow for alternative keystore design. They assume orbit-db-keystore design.
-   Architecture: IPFS-log underlies all Orbit databases.
-   Goal: make IPFS-log use signing and verifying in a way that works with a keystore, another OrbitDB, or a contract
-   Goal: generic extendable interface for access controller, for orbitdb instance, IPFS, or a keystore, or a contract.


## Generating keys

### Wallets
From [Thiago's Notes](https://gist.github.com/coyotespike/264b771fd5b0b10e246b1c09f7c941b7):

Wallets we need to cater for specifically


-   Ethereum wallet
-   MEW
-   Metamask
-   hardware wallets (trezor, ledger nano, bitbox)

### Generating keys, notes from Thiago's research
- it's possible to generate keys using something like a HD wallet
- how to tie it back with other types of wallets is unclear. 
- having a passphrase separated for orbit keys would be easier. 
- we could also try to find a way to submit a proof that you own the address that is allowed to write to orbit, this way we wouldn't need to link the keys upwards
- We could also try using a contract that maps keys to addresses to solve that part of the problem


# 2. Permissions

## [OrbitDB issue](https://github.com/orbitdb/orbit-db/issues/292)

## [DSGuard Contract](https://github.com/dapphub/ds-guard)
## [shamb0t's example](https://gist.github.com/shamb0t/d1a9d064a6a8040f916e62972cdfe4a5)

## Access Controller

- [Current Implementation](https://github.com/orbitdb/orbit-db/blob/master/src/access-controller.js)

- [Contract-Based Access Controller](https://gist.github.com/thiagodelgado111/4396a9f3f16b0840c3eb01e7502be73e)

- [IPFS-Based Access Controller](https://gist.github.com/thiagodelgado111/262ff49b149743ff388ff4295e4674fa)

- [Orbit-Based Access Controller](https://gist.github.com/thiagodelgado111/5ba3d5ae087eb5c891627575cde714b8)

- [Orbit-Based Access Controller by haad](https://gist.github.com/haadcode/d36b5e75b95e95fc1b15479c8defbe46)

- [Interface for Access Controllers](https://gist.github.com/thiagodelgado111/a70394fa5d65f2871370bfe4d6c0b845)

## [Laurent's plan](https://gist.github.com/lsenta/96692b4cbd63673d497e83f2a3217cc8)

## Permissions Model

- Capability-based or role-based model

- Whitelist model and signing payloads

# 3. Architecture
This architecture, once fully understood, largely explains the proposed changes :-)

OrbitDB.js uses ipfs-access-controller (which inherits from access-controller) to create and save into IPFS an access-controller.

1. OrbitDB.js uses keystore.js to create a key, and puts this in the ipfs-access-controller array.
    -  https://github.com/orbitdb/orbit-db/blob/master/src/OrbitDB.js#L241
2. The ipfs-access-controller is saved to IPFS, and its hash is then included in
the new database hash. For that reason the permissions are immutable. Change
permissions, and the database hash changes. This is an elegantly simple security
model. 
    - https://github.com/orbitdb/orbit-db/blob/master/src/OrbitDB.js#L245
3. the access controller (and key) are passed through the database types to orbit-db-store.
    - https://github.com/orbitdb/orbit-db-kvstore/blob/master/src/KeyValueStore.js#L10
4. orbit-db-store double-checks OrbitDB's work, using the keystore and key if passed down, and if not also creating defaults.
    - https://github.com/orbitdb/orbit-db-store/blob/master/src/Store.js#L45
5. orbit-db-store passes this key, and the access array, to ipfs-log.
    - https://github.com/orbitdb/orbit-db-store/blob/master/src/Store.js#L60
6. ipfs-log checks if the key is in the access array, and if so adds an entry.
    - https://github.com/orbitdb/ipfs-log/blob/master/src/log.js#L20
    - https://github.com/orbitdb/ipfs-log/blob/master/src/log.js#L214
7. ipfs-log/entry.js uses the keystore and key to sign and verify entries.
    - https://github.com/orbitdb/ipfs-log/blob/master/src/entry.js#L46
    
### Further Notes
 ipfs-log/log.js, log.append, checks for write permissions. It doesn't verify, but decorates the entry.

 ipfs-log/log.js, log.join, checks for write permissions, and also verifies each entry.

 - orbit-db-store Replicator loads entries by creating a new Log for each one,
   then flattening and finding uniques, then fires 'load.end' event.
 - orbit-db-store Store attaches onLoadCompleted to that event, and runs
   oplog.join for each entry.
 - Thus, we `append` for our own entries, where we check we're in the write permissions,
   and then decorate the entry with signature and public key.
 - For all other entries, we `join`, where we check write permissions and verify the entries.


# 4. Plan of Attack
## Permissions
- [ ] Create an access controller interface which can accept any type of access controller, or create a base class
- [x] Change `src/OrbitDB.js` to create the database using a passed-in access controller, or a default.
    - Here: https://github.com/orbitdb/orbit-db/blob/master/src/OrbitDB.js#L228
- [x] Change `orbit-db-store` in the same way
- [x] Change `ipfs-log` so that it does not sign or verify entries
    - It merely receives and returns entries, and updates and merges them. 
    - Alternatively, ipfs-log receives any ol' sign/verify functions and applies them
- [x] Change `access-controller` so that it is a base class for any access controller
- [x] Change `ipfs-access-controller` so that it handles signing and verifying, not just storage
- [ ] Create `orbit-access-controller`, `contract-access-controller`
- [ ] Create `AccessControllerWithChildKeys` (probably its own epic)

## Keystore and Keys
- Generate orbit keys from Ethereum keys
- Keystore

# 5. Future Database Changes
## Orbit
- js-ipfs garbage collection
- data migrations
- Don't store orbit keys in localStorage 
- Can the database be pinned if the client restricts read access?
## Colony
- Can we filter by unread messages in inbox?
- Can we encrypt readness?
- Should not have to press 'refresh' button to get new messages
- Followers benchmarking