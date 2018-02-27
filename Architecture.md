### Components:

#### Data Structure:

- extended trust chain (DAG)

  - transaction blocks

  - checkpoint blocks

Append only to the local trust chain and read only for validation.

#### Services:

Each service runs in parallel and is non blocking.

- Consensus
  - a recursive loop running HufflePuff 
    - an asynchronous byzantine consensus algorithm based on honeybadgerbft
     - select checkpoint blocks and a deterministic set of fascilitators for the next round of consensus
    - after each round of consensus a new round begins
    - it is non blocking so transactions and validation can continue to happen
  
  - consensus is met within each set of nodes at the same level
  - every node in each round sends their checkpoints blocks set to the fascilitators
  - fascilitators propose a set of checkpoint blocks, the set union from some threshold of nodes is taken 

  - fascilitator selection uses:

    -  a combination of temporal page rank and REGRET

  - broadcasts checkpoint blocks to parent
  

- Validation

    - needs to validate the entire counter party chain?

- Transactions

  - signs and sends transactions
  - the receieving party also signs and adds this transaction to their local chain
  - determines routing

- Dynamic Partioning:
  - maintains the state of the node and the DHT
  - determines routing for a transaction or parent checkpoint broadcast
  - For parent node types it determines if nodes should be kicking out of the DHT?
  - Nodes leaving and joining different tiers and clusters depending on load and repuation.
  
  
### Questions:
- Do we need to send the entire history for validation of a transaction since we are dealing with currency? The checo paper seemed to imply so (total fork detection).
- What happens when there is a conflict? Does each node overwrite it's chain with the consensus block? What happens to pending transaction blocks?
- Does routing always go through a parent? Are child cluster transactions always gossiped to parents?
- Do fascilitators only agree on checkpoint blocks not transaction blocks?
- Do fascilitators broadcast checkpoint blocks to only parents or children also?
- how does timing of transaction signing work if the receiver node is offline?
- how does validation failure propagate to the reputation score? do multiple nodes have to validate?
- can transactions differ for two related nodes between checkpoint blocks?
- on crash and restart, how do I recover state that has been missing since I have not been a part of consensus rounds for a long time? do I have to validate everything again?
- what is the total lifecycle of a transaction? How does it interact with the tiers. How is this secure?


