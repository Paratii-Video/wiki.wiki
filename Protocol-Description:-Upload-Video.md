## Actors

* **Creator** A human that creates videos
* **Player** The paratii Player, a software app that runs in a browser. It's primary purpose is to play videos.
* **Portal** The paratii portal, a software app that runs in a browser that offers an interface to all Paratii services.
* **Local IPFS node** An in-browser IPFS node that can be used to store and retrieve files from the iPFS network.
* **Transcoder** A (centralized, for now) service that transcodes videos. It is also an IPFS node and speaks the `paratii-protocol`. [1] 
* **`Videos.sol` registry** A contract on the ethereum blockchain where videos are registered
* **`TranscodingJobs.sol`** A contract on the blockchain where transcodign jobs can be posted by creators and accepted by transcoders.
* **Pinner** An ipfs node that promises to "pin" a file - i.e. promises to keep it available.


## Staking

Before being able to accept transcoding jobs, the transcoder must put money in escrow for a certain period of time (order or months). In other terms, we will ask them to **stake** some PTI in order to obtain the right to do transcoding jobs The transcoder may loose this stake if she cheats.

(We are not going to bother now abotu thinking of ways that cheating may be proven)


 
## Steps

1. **Creator** visits the **Portal** to upload a video.
1. Creator gets presented with a screen telling her if  what funds (ETH, PTI) she needs to upload and transcodes a video, and where to get these funds if she does not have them. This will include an **estimate** of the transcoding costs (based on size and length of video).
1. When preconditions are met, creator inputs lots of data (title, ownership, lenght, description, monetization model) and selects a raw file, clicks send.
1. Portal writes the data of the file (not the raw file itself, of course) to the blockchain, to the **`Video.sol` registry**.
1. Portal spins up an **local  IPFS node** (if it had not done so), uploads the raw file, and receives a hash `rawHash`
1. Portal posts a request for a **transcoding job** to `TranscodingJobs.sol` with the `rawHash`, together with maximum price `maxPrice` of PTI she is willing to pay (and probably some other conditions, like time limits). She must send `max_price` PTI, which will be locked in the contract. The uploader can cancel the job (as long is it not accepted) and will be fully refunded.
1. A **transcoder** scans the `TranscodingJobs.sol` contract for new jobs, and accepts the job, and transcodes the file.
1. Ïf an error occurs, the transcoder will a) register the error on the blockchain. If the error is caused by the uploader, the transcoder may keep all the money. If the error is caused by the transcoder, the money is left in escrow, and the uploader can cancel the job and reclaim the money (again, we leave the arbitrage question in case of conflict for another occasion)
1. If, instead, all is well, when transocding is done (this may be _much_ later_), a new hash `ipfsHash` with  the transcoder will a) update `TranscodingJobs.sol` by registering that the job is done and resulted in `ipfsHash` and b) the transcoding service will register the `ipfsHash` on the `Videos.sol` registry [3]
1. The transcoder now requests Portal sends a message over the `paratii-protocol` to the "Pinner" to pin `ipfsHash`. [4] [5]


## Notes

[1] In a future iteration, the centralized transcoding service may be replaced by an (open) network of transcoders, or with an integration with LivePeer)


[3] The `ipfsHash` must be written to the blockchain by the transcoder, because the Portal will typically have gone away (transcoding takes up an amount of time in the order of the length of the vid). This presents a problem: how does the transcoding service obtain permission to write to the Videos.sol registry? There are many schemes possible, the most elegant would be that if the portal could somehow send (offchain) a token that gives the right to one single write of to that particular record.w

[4] In the current iteration, pinning is done by the transcoding service, so all next steps are not part of the first iteration. In "The Future", this whole "pinning" part should be taken care of the by fileCoin protocol. An open question regards the payment for this pinning - which depends on the protocol used (For example, the payment comes from the portal, will probably be locked in some onchain contract or payment channel, and then, on a tit-for-tat basis, be paid out to the pinner for the duration of the pinning period.. )

 
------------

See https://github.com/Paratii-Video/wiki/issues/21 for discussions about this page
