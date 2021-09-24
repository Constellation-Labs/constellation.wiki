On this page we collect information on relevant related crypto project and outline distinguishing aspects. 

**Note to contributors:** This is not for advertisement but for development information. Possible problems with the Constellation solution should be explained in the same fashion as problems with other protocols.

## :writing_hand: Articles

The medium article [*How Constellation is different than Blockchain*](https://constellationlabs.io/blog/index.php/how-constellation-is-different-than-blockchain/) discusses commonly used terms and thereby works out what differentiates the approach from most "crypto space projects". 
A first side-by-side comparison to various such projects is then provided in the online article
[*Scaling through the HyloChain Consensus Architecture*](https://medium.com/hackernoon/dlt-scaling-through-the-hylochain-consensus-architecture-6970b1773c5b). 

## :dog2: Docs
More information on *why* Constellation differs from various approaches discussed here can be found in the [/docs](https://github.com/Constellation-Labs/constellation/tree/dev/docs) and in particular under
[**/docs/design-choices**](https://github.com/Constellation-Labs/constellation/blob/dev/docs-gh-pages/design-choices.md).


## :twisted_rightwards_arrows: DAG projects

Here are two videos introducing you to the DAG alternative to the classical blockchian (a simple DAG in itself):

* [Jackson Palmer](https://youtu.be/LtWUJtnQbKs), [Nikolaj-K](https://www.youtube.com/watch?v=5hg8Ahp3d58&list=PL_vIhjXh1UTpRShlXYlItkXPjIS5aWLPH&index=5)

Both of those discuss IOTA as the primary example.

### [Iota (website)](https://www.iota.org/)

Iota is an early DAG protocol for - as the name suggests - internet-of-things applications. It implements an interesting tip-selection scheme and relies on proof-of-work (PoW) to validate two nodes in the "tangle" graph data structure at at time. As opposed to that project, Constellation is from ground up designed with a gossip protocol and general dApp integration in mind. [Here is an article](http://elm.nyc/research-1/2018/2/15/iota-tangle-eli5) breaking down the "tangle" DAG data structure.

### [Fantom (website)](https://fantom.foundation/), [Fantom (github)](https://github.com/Fantom-foundation/), [Protocol (andrecronje github)](https://github.com/andrecronje/lachesis)

Fantom is a also a scalable gossip protocol improving over Byzantine Fault Tolerant consensus, mostly led by Asian devs. Unlike the more agnostic approach to dApps by Constellation, Fantom implements a register based variant of the Ethereum VM.
As a remark, they provide a small comparion over various DAG protocols 
[here in a paper](https://github.com/Fantom-foundation/fantom-lachesis/blob/master/FANTOM_Paper.pdf)
on their github. 
See also this interview on [DAG protocols (Ivan on Tech)](https://youtu.be/DT5SZAO8jlU) with a team member.

### [holochain (website)](https://holochain.org/)

The [holochain FAQ (github)](https://github.com/Holochain/holochain-proto/wiki/FAQ) is a resource that will answer many questions one may have about Constellation as well.

### [Byteball (whitepaper)](https://www.google.com/search?q=byteball&oq=byteball&aqs=chrome..69i57j0l5.1312j0j4&sourceid=chrome&ie=UTF-8)

### [Hashgraph (website)](https://www.hederahashgraph.com/)

## :fast_forward: Projects using a functional language approach

From a practical perspective, functional languages are often advertised for lending themselves to less bug prone, clear and parallelize code. The first two of those aspects are generally desirable, and the later depends on the domain. And indeed, e.g. the MapReduce approach referenced on the recommended-readings stems from the functional programming realm. 

### [Cardano](https://www.cardano.org/en/home/), [(github)](https://github.com/input-output-hk/cardano-sl)

The core implementation of Cardano (see the "settlement layer" repo linked above) is written in Haskell, a purely functional language. Designed by academics in the later 80's to study a pure functional approach, lazy evaluation, algebraic data types, type inference and more (see 
[this nice history outline](http://haskell.cs.yale.edu/wp-content/uploads/2011/02/history.pdf)), it has a steep learning curve. 

Scala is a younger multi-paradigm language with features such as classes/traits and an elaborate type system as well. As it compiles on the Java virtual machine (JVM), with Java led by Oracle), it quickly gained a large user base and ties to convenient tools also for business-type programmers. The para-protocol approach to dApps that's mentioned in the FAQ makes heavy use for the sub-typing system.

Both of those functional languages are in continuous active development.

Haskell also plans on integrating a particular virtual machine for dApps and the project develops a custom functional language (Plutos) to compile to it, among other languages. In fact, the researchers at Cardano maintain a small 
[other-projects overview](https://github.com/input-output-hk/plutus/tree/master/docs/notes/RelatedWork)
document folder themselves.

Cardano is a blockchain project with a variant of proof of stake (PoS).

### Projects writing their core implementation in *Scala*
[RChain](https://www.rchain.coop/), [(github)](https://github.com/rchain/)
and 
[Waves](https://wavesplatform.com/), 
[(github)](https://github.com/wavesplatform/) as well as 
[V-Systems](https://www.v.systems/), [(github)](https://github.com/virtualeconomy).

RChain also develops a custom functional language ([Rholang](https://github.com/rchain/Rholang)) geared towards distributed computing. 

## :currency_exchange: Cross chain liquidity projects

### [Polkadot (website)](https://polkadot.network/)

### [Cosmos (website)](https://cosmos.network/)

### [Interledger (website)](https://interledger.org/)

## :angel: Reputation Based Consensus projects

### [Ripple (website)](https://ripple.com/)

### [Skycoin (website)](https://www.skycoin.net/)

## :space_invader: Cellular Automata models

### [NKN (website)](https://nkn.org/)
