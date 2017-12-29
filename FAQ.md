# Frequently asked questions about The Constellation Protocol

## Can Constellation be used to make a cross chain token swap? 
Yes.

## How does a microservice relate to a smart contract?
Microservices are off chain applications that execute smart contract logic. They are concurrent processes unlike smart contracts which must be every node in the network

## How does Constellation prevent a double spend attack?  
Our dag architecture prevents against this. Every node notarizes its transactions in a personal chain and that transaction is signed by the second party. Thus transaction order is always preserved and if transaction order is preserved, double spends are impossible. 

## How do nodes in different galaxies transact with each other? 
All nodes, galaxies included, are instances of the same application. They all keep track of their local cluster but also run a peer finding sub process which allows new nodes to find a cluster.

## How does one establish a reputation with proof of meme when they begin?
They open the constellation app and click a button that says “join the network”. This makes their rep score grow. This will drain your battery and cost data. When they want to leave they must press the “leave the network button” and wait for a minute or so otherwise they will fuck things up for the network and lose points.

