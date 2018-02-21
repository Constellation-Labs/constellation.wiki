# Welcome to Constellation ✨❤️🌈🚀\

### [Installer] (https://github.com/Constellation-Labs/constellation/pull/35)

### [FAQ](https://github.com/Constellation-Labs/Whitepaper/wiki/FAQ)
 
#### Basic Architecture
![Basic Architecture](https://github.com/Constellation-Labs/hylochain/blob/master/basic%20architecture%20-%20Page%201.svg)

##### The basic idea is to use a recursion scheme to implement chain fibering. The constellation DAGchain is a self similar structure made up of local consensus clusters. The resulting block of each cluster bubbles up to the highest cluster and then the master chain. In addition to fibering, each successive layer on top of a basic node serves as a router/master node for the nodes beneath it. It's also cool to see that it is a fractal.



#### Hylomorphism aspect
![Hylomorphism aspect](https://github.com/Constellation-Labs/hylochain/blob/master/basic%20architecture%20-%20Page%202.svg)

##### When we look at the relationship between nodes and blocks, we can see very clearly that block -> node is an unfold operation (nodes gossip tx's and/or previous blocks which fills their tx buffer) and node -> block is a fold operation (the buffer gets hashed.) One of our goals is to define types for a constellation node and its chain that follow this underlying algebraic structure.

