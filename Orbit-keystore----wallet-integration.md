Wallets we need to cater for specifically
================

- Ethereum wallet
- MEW
- Metamask
- hardware wallets (trezor, ledger nano, bitbox)

NOTE: We can’t plug in a wallet into orbit. Taking actions to sign every entry, it’d be a terrible experience for users and we need to be able to revoke keys, doing that per ethereum account would get pretty annoying too.


Permissions
================

- We need to be able to control permissions on the blockchain side of things, where we have consensus, reputation , etc.
- Access controllers: we need to be flexible. Allow devs to use orbit, ipfs, ethereum, whatever
- Model: we can use either a role-based model or a capabilities-based model (see how our beta handles permissions)
- Capabilities-based model will demand some changes because nowadays, ipfs-log entries are based on a key so the signature can be checked in other peers. How dow we do that if we need to verify a signature and if the author of that entry has the permission to perform a given operation?

NOTE: In the case that ethereum node isn’t up-to-date, it might be necessary to put new entries in some kind of queue to be retried later otherwise they’d get invalidated

NOTE2: Is it possible for us to have a contract that just generates a unique id per entry and sign it if the wallet plugged to the contract is allowed to do the change?

NOTE3: orbit-db-keystore, ipfs-log and access controllers should be changed. ipfs-log shouldn’t know about keystore implementation details (use sign and verify functions passed via constructor to the log instead), the keystore has a few unused methods, the access controller should get the keystore and interface with the ipfs-log instead of passing the keystore to the log

Keys
================

NOTE: Currently, orbit stores users keys on the localStorage. That needs to change!


In the ideal scenario, we generate a master-key from an ethereum account that will be used to manage permissions on the blockchain and that master-key generates child keys that are used to sign entries on orbit (per db instance or per dapp)

- We might need a way to map ethereum addresses to keys in a contract that controls permissions
- We might wanna keep a blacklist in a contract so orbit peers can take that from the blockchain instead of trying to keep its own list
- Maybe another option to the ideal scenario above, we could submit a “proof” that is something predefined and signed by an account so the contract can recover the address and use it. In this case, it wouldn’t be necessary for the master key to be derived from the address