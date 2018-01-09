**This document describes the stack of our prototype, and is outdated (we dropped meteor)**

# Purpose
This document is meant to help debrief newcomers on the technical aspects of the codebase. Possible use cases are new team members who are trying to learn where to look for logic and when existing team members need to interface with unfamiliar aspects of the code.

# Introduction
So long as the codebase is active, the technical details of the underlying framework will change and pieces of this document will become outdated. We strive to keep it up to date. 

The document is broken down into sections that describe how we use our stack and how this will change with our roadmap. 

# Introduction to the Stack
Our current stack currently consists of:

- [Meteor](https://www.meteor.com): Front and back-end glue that holds the app together with MongoDB.
- [Solidity](https://solidity.readthedocs.io/en/develop/): Ethereum contract code that is deployed onto the Ethereum blockchain
- [IPFS](https://github.com/ipfs/js-ipfs) (js implementation): decentralized data storage. We intend to migrate from MongoDB that Meteor manages to IPFS

We also use the following suites for testing our code:
- [CircleCi](https://circleci.com/): For continuous integration
- [Truffle](http://truffleframework.com/docs/getting_started/solidity-tests): For testing Solidity 
- [chai](http://chaijs.com/api/assert/): For testing the js backend

## Meteor
### Resources
### Introduction
Meteor is a full stack javascript framework that stores back-end data in MongoDB. We intend to migrate all data stored in MongoDB to decentralized storage systems such as the Ethereum blockchain and IPFS.
### Entry Points
### Testing


## Solidity
### Resources
- [Stack Overflow](https://ethereum.stackexchange.com/): This is honestly the best place to get a fast accurate answer to your questions.
- [Solidity docs](https://solidity.readthedocs.io/en/develop/): Many technicalities left out, but still a good reference.
- [Zepplin Solidity](https://github.com/OpenZeppelin/zeppelin-solidity): We use Zepplin for base contracts. These often serve as good examples.

### Introduction
Solidity is a C like language that compiles smart contracts onto the Ethereum blockchain. Paratii uses it to compile its smart contracts onto the Ethereum blockchain.

### Architecture
Since contracts may be updated, and their addresses are not necessarily known before deployment, we have a [ParatiiRegistry](https://github.com/Paratii-Video/paratii-contracts/blob/master/contracts/paratii/ParatiiRegistry.sol) which maps the plaintext names of contracts to their addresses on the blockchain. This is also useful for testing purposes. In general, contracts have to be created before other contracts that depend on them so they can be registered in the `ParatiiRegistry` before their dependencies. Contracts registered later can then query the registry for the addresses of the previously registered contracts given hardcoded names of their dependencies.

The other contracts generally govern (or are ideally meant to govern) a single action taken by the user. This action generally results in one or more `Events` that cue listeners in js land to do something in the front or back end. This generally involves updating metadata (such as view count and ownership of video content). Metadata storage is currently an active area of research, but building off of [Peerpad](https://github.com/ipfs-shipyard/peerpad)'s system seems to be the most promising solution. The action often also triggers one or more exchange of tokens or ETH.

So in general, a contract should govern:
- A single action.
- Update one piece of metadata about that action.
- Exchange tokens according to the system's predefined cryptoeconomic rules.

### Entry Points
The [https://github.com/Paratii-Video/paratii-contracts/blob/master/contracts/paratii/VideoStore.sol](VideoStore.sol) contract currently contains the most thorough example of a contract that alters metadata, triggers events, and exchanges tokens. It is currently designed to exchange tokens when a video is purchased and triggers methods from other contracts that handle updating metadata. It is also one of the more concise contracts. However, any of the `.*Registry` contracts are fairly self-explanatory.

### Testing
We currently use the Truffle framework to test our Solidity contracts. This framework is relatively new and has a lot of quirks. Here is a list of common causes of common errors:

- `Invalid Opcode` (that doesn't refer to a file that you wrote): Probably some contract referencing some contract trying to find a contract that isn't in the `ParatiiRegistry`. Make sure all the contracts are registered in the right order with `ParatiiRegistry`.
- `Invalid Opcode` (that refers to a contract you wrote): This is probably some undocumented quirk in the solidity compiler. Check the warnings, ask stack overflow, when in doubt try to adapt some functional code that does something similar to what you want to do by changing it line by line.

## IPFS
### Introduction
### Resources
### Entry Points
### Testing 
