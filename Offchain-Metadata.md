# Offchain Metadata
Here we describe our best options for storing Paratii's metadata the market's best existing and emerging decentralized data storage.

# Purpose
Storing data on the blockchain is prohibitively expensive. There has been some existing research into storing data in a fully peer to peer manner. Parratii currently uses [IPFS](https://ipfs.io/) to store its videos. IPFS uses a Kademlia-like an algorithm to route requests for hashes of files to a node whose address is closest to the file's hash according to the XOR metric. However, IPFS uses content addressable storage and currently does not work well with mutable data.

## IPFS Options and  Resources
IPFS could potentially store mutable data with the following systems (in development at the time of this writing):

* [InterPlanetary Naming System](https://github.com/ipfs/faq/issues/16)
* [InterPlanetary Record System](https://github.com/ipfs/specs/tree/master/iprs) 
* [Git style versioning in IPFS datastructures](https://github.com/ipfs/notes/issues/23)

Git style versioning has not received any recent signs of development (in public) despite it first being seen in the original IPFS paper. While there isn't a complete spec on IPRS, the general idea seems to be an overlay of the [IPLD](https://github.com/ipld/specs/tree/master/ipld), which is basically storing an extra layer of JSON metadata within IPFS hashes. This metadata can link to other content. IPNS has been developed most extensively but is the most limited in use. The idea amounts to replacing the file hash with a hash of its owner's public key. The owner is then responsible for forwarding queries to the current value of the hash.

### IPNS
IPNS is well integrated into the IPFS framework but can be limiting because it requires individual nodes to be responsible for tracking the content of what would otherwise be distributed data. This effectively creates a point of centralization at the nodes responsible for tracking hashes of mutable content.

### IPRS
IPRS proposes a record system with signatures based on the [IPLD](https://github.com/ipld/specs/tree/master/ipld) system. This appears to be a work in progress, with an incomplete spec and no known implementation in any codebase. However, since it is an overlay of the IPLD, it might not be out of the question to develop and use a simple implementation of the idea. It is hard to tell whether this is in active development or an abandoned appendage, but in 2015, there was work on an [example javascript implementation](https://github.com/libp2p/js-iprs-record).

The IPRS specs as they stand might be useful as a format for metadata on IPFS. 

### Minimalist IPFS Updates 
Git integration first appeared in the original IPFS whitepaper. There has, however, been limited progress towards a function implementation. However, given IPLD and building on the ideas of IPRS, it might not be out of the question to implement the idea. 

As a minimalist implementation, we might store a file with the following record format:

```
data object {
  'data': <raw mutable data'>,
  'parent': <hash of parent record>,
  'validator': hash of validator,
  'signature': <multisiganture with public keys of IFPS node "owners">,
}
``` 

The `signature` field would involve a signature of all IPFS node public keys approved to make child commits. The keys should sign a hash of a record that includes all fields *except* the signature. The parent should be a hash of the entire parent data object (signature and all) that can be found on the IPFS filesystem.

The `validator` as described by the IPRS specs is a hash of a function that checks the validity of the data object. While this is useful in its own right, the idea can also be adapted to check for *updates* of the existing data object. This function might query each of the public key addresses in the multisignature for updated files of the hash of the current file. This could be done using the IPLD/IPNS system with links. Each node with a public key in the signature stores a link with an address given by a parent record that points to the hash of a child commit. The function could check whether any of these links exist on the public keys. If a child commit is found, either a conflict resolution rule must be established, or the system can use CFDT (conflict-free distributed replicated data-type) as seen in the Peerpad system described below. Peerpad also makes use of the IPFS [pubsub](https://ipfs.io/blog/25-pubsub/) functionality in which updates snapshots upon updates by peers.

Note that `validators` can also be Ethereum smart contract addresses.

## Third Party Options
In addition to existing and emerging IPFS functionality, there are third-party databases that need to be explored in more depth:

* [Orbit-db](https://github.com/orbitdb/orbit-db) stores arbitrary key value pairs with IPFS.
* [Peerpad](https://github.com/ipfs-shipyard/peerpad/blob/master/docs/ARCHITECTURE.md) Peerpad is a peer to peer text editor that may provide some insight for decentralized storage and consensus of mutable metadata.

## Orbit-db
Orbit-db stores arbitrary key-value data over IPFS, however, we need to further investigate the degree to which this database is distributed under the hood.

## Peerpad
Peerpad uses [Y.js](https://github.com/y-js/yjs) to store text files as CRDT and performs a constant update of the document through peer to peer communication. A snapshot is stored in an updated database backend, which in the case of Peerpad is IPFS. This can be very useful for offchain updates of data. In fact, it might be a good idea to employ `web3.js` event hooks to initialize peer to peer communications in a similar manner. The final IPFS address of the new snapshot should, however, be periodically updated on the blockchain.

This process could conceivably be combined in the peer to peer communication when `web3.js` events trigger updates on IPFS. When the hash is updated, a smart contract is contacted to update the hash of the metadata on the blockchain. Within this system, Paratii could use any appropriate (in memory) database and simply store the hash of the database state on IPFS.

