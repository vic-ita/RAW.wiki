Here is briefly explained the security mechanism used by **RAW DHT**. Reading this page can give you a flavor of how RAW DHT works but, of course, this is no more than a sketch. If you are interested in the details securing the system please refer to my Ph.D. thesis "Randomness, Age, Work: Ingredients for Secure Distributed Hash Tables". My thesis will be available online on [University of Padua's archive](http://paduaresearch.cab.unipd.it/); I will update the link as soon as the system makes the document available.

## Introduction

Distributed Hash Tables (DHTs) are a popular and natural choice when dealing with dynamic resource location and
routing. DHTs basically provide two main functions: saving <key, value> records in a network environment and, gven a key, find the node responsible for it, optionally retrieving the associated value. However, all predominant DHT designs suffer a number of security flaws that expose nodes and stored data to a number of malicious attacks, ranging from disrupting correct DHT routing to corrupting data or making it unavailable.

A particular kind of attack is called Node Insertion. In this kind of attack a malicious node that join and participate in the DHT look-up protocol correctly, however when it is asked it deny the existence of data it is responsible for. Alternatively, it might claim to actually store data when asked, but then refuse to serve it to clients. Also, it could serve bogus routing information during exchanges (correctly carried out) with other nodes. To specifically hide a particular resource by means of a Node Insertion attack, the attacker needs to strategically position one or more node IDs. These IDs are selected according to the DHT’s distance function in a way that makes of them the most suitable resource’s owner identifiers.

To avoid this (and other) attacks, we extended a "basic" DHT design adding to it three ingredients: **Randomness**, **Age** and **Work**. These three ingredients can be granted by just two new primitives: _getSeed_ and _isOldWorker_.

## Two primitives

The _getSeed_ primitive can be used by a node at any time enabling it to retrieve a “random seed” – namely “random seed” is a random byte string. Data returned by _getSeed_ must: be a network-wise consistent value; change every T time units; and, obviously, it can not be guessed or foreseen before the random seed itself is actually generated. The seed returned by this primitives can also be used to "mark" the various "seed epochs" occurring during the network's evolution.

The other primitive, _isOldWorker_, allows a node to know two things: if a node (identified by its ID) is "old" and if the node using such ID is providing some sort of proof of work to get the right to use that ID.
More precisely:

1. this primitive returns _true_ if a certain ID was choosen by a node during a seed epoch of a previous seed (relatively to the one currently returned by _getSeed_) but also the node inception is not “too old”. Otherwise – i.e. there is no evidence of the ID being incepted in a previous but reasonably recent epoch – _false_ is returned.
1. accessing this primitive a DHT participant can verify that inception of a certain ID required submission of a (valid) proof of work to the node that spawned it. This proof of work must be tied to the specific ID as well as to its inception’s seed. This certifies that the “right of use” to an ID has been “payed” by the node claiming such an ID, thus mitigating _Sybils_ outbreak.

## Primitives usage

The _getSeed_ primitive is used primarily to get a "salt" used to hash keys: the network hashes keys to map them onto the address space, but the mapping must change every time the random seed changes. Thus resources will unpredictably "rotate" after each "seed epoch".
The node responsible for any resource (i.e.: the closest to a resource address obtained hashing the resource's key) is considered "valid" only if it pass an _isOldWorker_ check. This implies that a node eligible as store repository for a resource choose its ID before knowing _which particular resource_ it would be made responsible of.
**Thus, a malicious node trying to perform a Node Insertion attack does not have a higher probability higher than that of an honest node to "obtain" a certain target resource.**

## Implementing the primitives

In **RAW DHT** primitive we chose to create a specialised block chain. Data stored in the block chain transactions authenticate nodes' IDs, while "special" block headers' hashes are used as _getSeed_ value.
In particular a node will pass its _isOldWorker_ check if:
1. its ID is stored in a block _preceeding_ the block prviding the current random seed
2. such block is not too far from the current "seed block" (i.e.: node is not "too old")
3. node's authentication transaction provides a vaild proof of work.