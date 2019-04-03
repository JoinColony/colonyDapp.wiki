## Principles


* Predictability
  * Follow this document, and keep improving it! Your colleagues/future self/ghost of dAppmas past will thank you.
 
* Clarity
  * Avoid ambiguity (e.g. `address` is ambiguous, `colonyAddress` is not).
  * Be parsimonious: at little as possible/as much as necessary (e.g. use `walletAddress` over `currentUserWalletAddress`).

* Pertinence
  * Static and stateful variables are defined once; use that as the source of truth to determine naming (e.g. try to not to rename `walletAddress` in a scope, but it can of course be passed to a function a `userAddress` argument).
  * Prefer function arguments to be named according to their purpose (e.g. a function that performs some action on behalf of a user address could use the argument `userAddress` over `walletAddress`).


## Nomenclature

### Users

* The generic name for a user address should be `userAddress` (try to avoid this, though, since there's usually more specific context).
* The current user's wallet address should be named `walletAddress`.
* Creators of e.g. tasks, comments, etc. should be named `creatorAddress`. 
* Founders/admins of colonies are a little different because we use the network's terminology: use `founderAddress` and `adminAddress`.
* User ENSNames should be named `username`.
* User profiles should be referred to as `user`.
* Task worker addresses should be named `workerAddress`.
* Task evaluator addresses should be named `evaluatorAddress`.
* Task manager addresses should be named `managerAddress`.

### Colonies

* Colony addresses should be named `colonyAddress`.
* Colony ENS names should be named `colonyName`.
* Colony profiles should be referred to as `colony`.

### Tasks

* Task IDs are currently known as `draftId`, not `taskId` (the latter will refer to the on-chain task ID).

### Collections

For collections of items, rather than these forms:

```
admins
founders
colonies
tasks
```

Prefer these forms:

```
adminAddresses
founderAddresses
colonyAddresses
draftIds
```

It's not necessary to go full [Hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation) given that flow defines types, but since types like `Address` aren't enforced (see [this branch](https://github.com/JoinColony/colonyDapp/compare/experiment/validated-nominal-string-types) for how this could be done), these names make it clear what we're working with.


### Specificity

When the scope concerns one colony/user/etc, this form is acceptable (though not ideal):

```
userAddress
```

When the scope concerns colonies/users/etc with some kind of distinguishing characteristic, this form is better:

```
creatorAddress
workerAddress
managerAddress
evaluatorAddress
```
