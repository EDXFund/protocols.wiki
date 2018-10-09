## Shard Block Pool

### Summary
New blocks will be broadcasted from all shard. Master chain node receives and caches them.

Master chain use a pool to deal with them:

![](/EDXFund/protocols/wiki/images/003/20181009-2025d648.png)  



Notify shard chains are forked on shard1 and shard4. We use different way to process them.

### Deal with forks :
Fork may happen on shard chain, so block of shard won't be processed immediately. Master Chain will pool them for six block-then 1st arrived block will be included into master block when sixth block arrives.

#### Forked in un-processed blocks
In shard 1, chain forked in #3933, now we only processed on #3922, two fored chain co-exist in shard1

#### Forked in processing blocks
In shard 4, when a new block arrives two indepent chains still exist in our pool. We should find which chain the new arrived block points to-in this example #2816, take the first block - which is #2812 into master chain's block.

#### Reject chains immediately
When one of two forked chain is selected, it will be included into master chain's block. Once included, the other forked chains shoud be discarded immediately. When master-chain block is received, all shard nodes should using the fork chain specified in it, and discard all alternative chain.
