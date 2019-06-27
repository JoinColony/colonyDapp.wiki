## Events

### Colony

#### COLONY_AVATAR_REMOVED
```    
{|
      ipfsHash: string,
|}
```

#### COLONY_AVATAR_UPLOADED
```
{|
      ipfsHash: string,
|}
```

#### DOMAIN_CREATED
```
{|
      domainId: number,
      name: string,
|}
```

#### COLONY_PROFILE_CREATED
```
{
      colonyAddress: *,
      colonyName: *,
      displayName: *,
}
```

#### COLONY_PROFILE_UPDATED
```
{
      description: *,
      displayName: *,
      guideline: *,
      website: *,
}
```

#### TASK_STORE_REGISTERED
```
{|
      commentsStoreAddress: string,
      draftId: string,
      taskStoreAddress: string,
|}
```

#### TASK_STORE_UNREGISTERED

```
{|
      draftId: string,
      taskStoreAddress: string,
|}
```

#### TOKEN_INFO_ADDED

```
{|
      address: Address,
      iconHash?: string,
      isNative?: boolean,
      isExternal?: boolean,
      name?: string,
      symbol?: string,
|}
```

#### TOKEN_INFO_REMOVED

```
{|
      address: Address,
|}
```
---

### User metadata & inbox
 
#### READ_UNTIL
```
{|
      readUntil: number,
      exceptFor: string[],
    |}
```

#### SUBSCRIBED_TO_COLONY
```
{| colonyAddress: Address |},
```

#### UNSUBSCRIBED_FROM_COLONY
```
{| colonyAddress: Address |}
```
#### SUBSCRIBED_TO_TASK

```
    {|
      colonyAddress: Address,
      draftId: TaskDraftId,
    |}
```

#### UNSUBSCRIBED_FROM_TASK
```
{|
      colonyAddress: Address,
      draftId: TaskDraftId,
    |}
```
#### TOKEN_ADDED
```
    {|
      address: Address,
    |}
```

#### TOKEN_REMOVED,

```    
{|
      address: Address,
|}
```

#### COMMENT_MENTION

```
    {|
      colonyAddress: Address,
      draftId: TaskDraftId,
      taskTitle: string,
      comment: string,
      sourceUsername: string,
      sourceUserWalletAddress: string,
    |}
```

---

### User profile

#### USER_PROFILE_CREATED,
```
{|
      inboxStoreAddress: string,
      metadataStoreAddress: string,
      username: string,
      walletAddress: Address,
    |}
```


#### USER_PROFILE_UPDATED,
```
{|
      bio?: string,
      displayName?: string,
      location?: string,
      website?: string,
    |}
```

#### USER_AVATAR_UPLOADED,
```
{|
      avatarHash: string,
|}
```

--- 

### Tasks

#### COMMENT_POSTED,
```
{|
      signature: string,
      content: {|
        id: string,
        author: Address,
        body: string,
      |},
    |}
```

#### COMMENT_STORE_CREATED,
```
{|
    commentsStoreAddress: Address,
|}
```

#### DOMAIN_SET,
```
{|
      domainId: number,
|}
```

#### DUE_DATE_SET,
```
{|
      dueDate: number,
|}
```

#### PAYOUT_SET,
```
{|
      amount: string,
      token: string,
|}
```

#### SKILL_SET,
```
{|
      skillId: number,
|}
```

#### TASK_CANCELLED,
```
{|
      status: typeof TASK_STATUS.CANCELLED,
|}
```

#### TASK_CLOSED,
```
{|
      status: typeof TASK_STATUS.CLOSED,
|},
```

#### TASK_CREATED,
```
{|
      creatorAddress: Address,
      draftId: string,
|}
```

#### TASK_DESCRIPTION_SET,
```
{|
      description: string,
|}
```

#### TASK_FINALIZED,
```
{|
      amountPaid: string,
      paymentTokenAddress?: Address,
      workerAddress: Address,
|}
```

#### TASK_TITLE_SET,
```
{|
      title: string,
|}
```

#### WORK_INVITE_SENT,
```
{|
      workerAddress: Address,
|}
```

#### WORK_REQUEST_CREATED,
```
{|
      workerAddress: Address,
|}
```

#### WORKER_ASSIGNED,
```
{|
      workerAddress: Address,
|}
```

#### WORKER_UNASSIGNED,
```
{|
      workerAddress: Address,
|}
```