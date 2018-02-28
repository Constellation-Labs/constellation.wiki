### Components:

#### Data Structure:

- extended trust chain (DAG)

  - transaction blocks

  - checkpoint blocks

Append only to the local trust chain and read only for validation.

#### Services:

Each service runs in parallel and is non blocking.

- Consensus
  - each tier performs consensus within it's own cluster after every round another begins, forever
  - each node in the tier uses the previous consensus block as input to determine the next consensus round's fascilitators. The first time it uses a seed from the genesis block. This function uses a combination of temporal page rank and REGRET to select a random sampling from the nodes in the cluster.
  - Every node in the cluster submits a block proposal containing transactions to each of the fascilitators.
  - The fascilitators use HufflePuff (based on honeybadger bft) to gain consensus amongst themselves.
  - Once a fascilitator node has gained consensus on the union of the proposed transactions and their ordering, it submits this block of transactions each node in the cluster that was not a fascilitator. This uses gossiping for efficiency.
  - Each non-fascilitator node waits to recieve a block from all of the fascilitators. It checks the validity of the block it receives.
  - Each fascilitator node then sends a personal signiture of the block to each non fascilitator node.
  - Once a non-fascilitator reaches a certain threshold of agreed upon blocks and valid signitures (it can check signitures because it knows the public keys of the fascilitators in this round) it can assume this block is valid and add it to it's own chain.
  - It can then broadast this block up to its parent tier where the same consensus process will proceed but now on the Block[Block[Transaction]] vs the lower tiers Block[Transaction] or Transaction
 
  - it is non blocking so transactions and validation can continue to happen

  - Questions:
      - when does the new consensus round kick off? After a nodes mempool reaches a threshold? What if it never fills? Timer also?


- Validation

    - 

- Transactions

  - signs and sends transactions
  - the receieving party also signs and adds this transaction to their local chain
  - determines routing

- Dynamic Partioning:
  - maintains the state of the node and the DHT
  - determines routing for a transaction or parent checkpoint broadcast
  - For parent node types it determines if nodes should be kicking out of the DHT?
  - Nodes leaving and joining different tiers and clusters depending on load and repuation.
  


