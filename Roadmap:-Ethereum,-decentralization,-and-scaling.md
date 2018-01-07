The core logic and data of Paratii are stored on the Ethereum blockchain. This brings about practical problems regarding costs, speed, and scaling - the "main net" is, as far as our purposes are concerned, expensive (in Dollars), it is slow (one block every 20s) and it does not scale well 

While there are different projects in the Ethereum space to scale the Ethereum network itself, we cannot wait for those to mature, and need a solution that works now.

This is our plan:

  * All Paratii transactions are stored in a **private Ethereum network** of nodes, based on **proof of authority**. This allows us to create new blocks as fast as we like; and without competitive mining, costs will remain minimal. 
  * As soon as we are out of the testing stage and starting to create real value, we will start to regularly **peg** the chain to the main net by saving checkpoints there. 
  * In this setup, tokens are only tradeable on our private net. For integration with other services (like exchanges), we'd want to have a token that is tradeable on the main net (i.e. token balances should be registered in an ERC20 Token contract on the main net) - i.e. creating a proper **side chain**.
  * In a later stage, mining can be decentralized as well. How that will be done will depend on the evolution of the space - it would be  a Polkadot-style approach, by switching to proof-of-work, etc.
  * The blockchain is not suitable for storing large amounts of data, and neither is it suitable for storing and managing unstructured data. We will use **IPFS** (and perhaps, at a later stage, Swarm) to store that data - hashes of the data will be stored on the blockchain
  * Neither Ethereum nor IPFS are particularly good at combining/searching/slice'n'dice. For that reason, the paratii network contains a (centralized) indexing component that indexes the data from blockchain and ipfs.


