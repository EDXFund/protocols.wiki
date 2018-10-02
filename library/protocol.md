
# EDX Protocols
### Declaim ： EDX is heavily inspired by Ethereum, Ideas and implements are based on Ethereum. Thanks for all Ethereum members.
<br>

![Welcom to use EDX！](assets/home-首页-1538479006000.png)

## Basic peer sync
- 两个对等端点连接\发送Hello后，发送各自的状态消息。 状态消息包括自身的ShardId,链的的总难度（TD)和哈希
- 满足如下条件时，节点将向对等端请求更新：
    - 双方的ShardId都是0xFFFF，并且对方的总难度值大于自身
    - 对方是0xFFFF，自身不是
    - 对方不是0xFFFF，自身是，但是对方对应的TD大于自身内记录的
- 同步过程如下：
    - 请求对方端点发送自身ShardId对应的哈希链（chain Of Hashes)。
    - 哈希链的信息存储在被所有端点共享的空间里，称为“工作池”。
    -  当某些哈希值在新的哈希链中存在，而本地的（哈希）链里没有时：
        - 向端点请求这些哈希对应的区块，并且把他们置为“处理中”，以免从别外一个端点中重复读取 peer.


### EDX Sub-protocol

**Status**
[`+0x00`: `P`, `protocolVersion`: `P`, `networkId`: `P`, `td`: `P`, `bestHash`: `B_32`, `genesisHash`: `B_32`,`ShardId`:`P`] 向一个端点通知本端点的 **ethereum** 状态. 本应该在初始化握手 _之后_ ，并且在所有其它消息 _之前_ 发送。
* `protocolVersion` 是以下之一:
    * `0x80` for EDX
* `networkId`: 0=Olympic (不再使用), 1=Frontier (主网), 2=Morden (停止使用), 3=Ropsten (测试网), 4=[Rinkeby](https://www.rinkeby.io/) 10=EDX 
* `td`: 最优链的总难度，整数，就是在区块头中的值。
* `bestHash`: 最优链的最新区块的哈希值.
* `genesisHash`:创世区块的哈希
* `ShardId`:所在的分片ID

**NewBlockHashes**
[`+0x01`: `P`, [`ShardId`:`U16`,`hash1`: `B_32`], [`ShardId`:`U16`,`hash2`: `B_32`], `...`] 指明网络上已经出现了一个或是多个新区块。列表最大可以表示256个新区块。为了最有效处理，如果消息里包含了发送节点应该是已知的哈希（通过以前的`NewBlockHashes`通知了节点的），这个消息将会被认为是不合理的，并且将降低发送节点的声望；同样，如果发送节点在后面的  `GetBlocks` 的回应中，拒绝回应本消息中包括的Hash对应的区块，那么同样认为这个消息是不合理的，发送节点的的声望值将被降低。

-   如果包含了与现有的重复或是不存在的（在后续请求对应详细信息时被拒绝）区块哈希，将会被认为不合法的，并且会降低发送者的声望。

**Transactions**
[`+0x02`: `P`, [`nonce`: `P`, `receivingAddress`: `B_20`, `value`: `P`, `...`], `...`] 表明一个（或多个）交易，端点应该保证将这些交易包含到自身的交易队列里。列表（由头`0x12`指明）中的项的格式是由EDX规范所描述，在一个会话中，节点不应该重复发送同一交易给对等端点。这个数据帧里至少应该包含一个交易.

**GetBlockHashes**
[`+0x03`: `P`, `hash` : `B_32`,`shardId`:`P`, `maxBlocks`: `P`] 请求某个`shardId`链的，从某个 `hash`开始的 `BlockHashes` 消息，最多允许 `maxBlocks` 项, 并不要求一定有 `maxBlocks` 个哈希值 - 可能会比这个少一些.

**BlockHashes**
[`+0x04`: `P`, `shardId`:`P`, `hash_0`: `B_32`, `hash_1`: `B_32`, `...`] 一返回一组分片`shardId`的区块的哈希值（后一个是前一个的子节点），这些哈希值（对应的区块）从最新到最旧的排列。

**GetBlocks**
[`+0x05`: `P`, `shardId`:`P`, `hash_0`: `B_32`, `hash_1`: `B_32`, `...`] 请求分片`shardId`对应链的区块 `Blocks` 信息，每一个区块由`hash`指定。注意：有可能不在一个消息中返回（数据量超过范围），您可通需要再次调用（使用剩余部分的`hash`)。

**Blocks**
[`+0x06`, `shardId`:`P`, [`blockHeader`, `blockBody`], `...`] 表征回应 `GetBlocks`的一个或多个区块. 列表中的项(在shardId之后)是区块内容，主链区块和验证分片的区块格式是不同的，具体的格式见[主链区块格式]()和[子链区块格式]()，在 `GetBlocks` 查询到的数据为空时，列表有可能为空。

**NewBlock**
[`+0x07`,  `shardId`:`P`, [`blockHeader`, `transactionList`, `uncleList`], `totalDifficulty`] 表征端点应该知道的一个新区块到达了，区块的内容的格式在主链和分片链上是不一样的，具体的格式见[主链区块格式]()和[子链区块格式]()
- `totalDifficulty` 是该分片的总难度.



**BlockHashesFromNumber**
[`+0x08`: `P`,  `shardId`:`P`,`number`: `P`, `maxBlocks`: `P`]
请求端点回应 `BlockHashes` 消息. 消息应该包含典型链上的`number`指定的最近的区块hash，同样应该根随Message should contain block with that of number `number` on the canonical chain. Should also be followed by subsequent blocks, on the same chain, detailing a number of the first block hash and a total of hashes to be sent. Returned hash list must be ordered by block number in ascending order.



**NewBlockHashes**
[`+0x01`: `P`, `shardId`:`P`,[`hash_0`: `B_32`, `number_0`: `P`], [`hash_1`: `B_32`, `number_1`: `P`], ...] 表征在网络中一个（或多个）新区块出现了。为了最优化处理，节点应该仅仅通知端点所有自身原来不知道的区块，一旦包含端点理论上应该知道的（节点通过接收以前的`NewBlockHashes`公告得到的通知）将被视为是格式不正确的，将会降低发送节点的声望；同样如果在后续的`GetBlockHeaders` 中拒绝了这个消息中的某个Hash对应的区块头，那么这个消息将会被视为格式不正确的，同样会降低的声望值。

-   如果包括了与现存的重复或是不存在（请求内容时被拒绝）的哈希，这个消息将会被认为是无效的，并且会降低发送者的声望值

**GetBlockHeaders**
[`+0x03`: `P`, `shardId`:`P`,`block`: { `P` , `B_32` }, `maxHeaders`: `P`, `skip`: `P`, `reverse`: `P` in { `0` , `1` } ] 请求端点返回`shardId`分片所对应的`BlockHeaders`。 必须回应一组从 `block` 开始的区块头列表，`block`可能是区块号或是区块哈希值。
-   从当 `reverse` 是 `0`的时候，表示从`block`开始增大；`1`的时候，`block`之前的。
-  `skip` 表示从`block`开始，跳过多少个开始计算
-  `maxHeaders` 最多读取多少个区块头

**BlockHeaders**
[`+0x04`,`shardId`:`P`, `blockHeader_0`, `blockHeader_1`, `...`]  `GetBlockHeaders`的回应. 内容列表(`shardId`后)的格式根据主链/子链的格式而不同 ，具体的格式见[主链区块格式]()和[子链区块格式]()，返回的数据区有可能是空。

**GetBlockBodies**
[`+0x05`,`shardId`:`P`, `hash_0`: `B_32`, `hash_1`: `B_32`, `...`] 请求端点返回 `BlockBodies` 消息. 表征我们需要读取由这些hashes指定的的区块数据。

**BlockBodies**
[`+0x06`, `shardId`:`P`,[`transactions_0`, `uncles_0`] , `...`]  `GetBlockBodies`的回应，列表中的数据项（在`shardId`之后）是一组不包含区块头的区块数据 ， 内容列表(`shardId`后)的格式根据主链/子链的格式而不同 ，具体的格式见[主链区块格式]()和[子链区块格式]()。列表有可能为空。

ELIMINATED: `GetBlockHashes`, `BlockHashes`, `GetBlocks`, `Blocks`, `BlockHashesFromNumber`

### Fast synchronization (PV63)

**GetNodeData**
[`+0x0d`, `hash_0`: `B_32`, `hash_1`: `B_32`, `...`] Require peer to return a `NodeData` message. Hint that useful values in it are those which correspond to given hashes.

**NodeData**
[`+0x0e`, `value_0`: `B`, `value_1`: `B`, `...`] Provide a set of values which correspond to previously asked node data hashes from `GetNodeData`. Does not need to contain all; best effort is fine. If it contains none, then has no information for previous `GetNodeData` hashes.

**GetReceipts**
[`+0x0f`, `hash_0`: `B_32`, `hash_1`: `B_32`, `...`] Require peer to return a `Receipts` message. Hint that useful values in it are those which correspond to blocks of the given hashes.

**Receipts**
[`+0x10`, [`receipt_0`, `receipt_1`], `...`] Provide a set of receipts which correspond to previously asked in `GetReceipts`.

### Session Management

For the Ethereum sub-protocol, upon an active session, a `Status` message must be sent. Following the reception of the peer's `Status` message, the Ethereum session is active and any other messages may be sent. All transactions should initially be sent with one or more Transactions messages.

Transactions messages should also be sent periodically as the node has new transactions to disseminate. A node should never send a transaction back to the peer that it can determine already knows of it (either because it was previously sent or because it was informed from this peer originally).

### Upcoming changes
- [Light Client Protocol](https://github.com/ethereum/wiki/wiki/Light-client-protocol)

### Changes (PoC-7)
- [NewBlock Message](https://github.com/ethereum/wiki/wiki/NewBlock-Message)

### Changed (PoC-6)
- [Parallel Block Downloads](https://github.com/ethereum/wiki/wiki/Parallel-Block-Downloads)