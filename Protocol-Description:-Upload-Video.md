## Actors

* **Creator** A human that creates videos
* **Player** The paratii Player, a software app that runs in a browser. It's primary purpose is to play videos.
* **Portal** The paratii portal, a software app that runs in a browser that offers an interface to all Paratii services.
* **Local IPFS node** An in-browser IPFS node that can be used to store and retrieve files from the iPFS network.
* **Transcoder** A (centralized, for now) service that transcodes videos. It is also an IPFS node and speaks the `paratii-protocol`. [1] 
* **`Videos.sol` registry** A contract on the ethereum blockchain where videos are registered
* **Pinner** An ipfs node that promises to "pin" a file - i.e. promises to keep it available.

## Steps

1. **Creator** visits the **Portal** to upload a video.
1. Creator gets presented with a screen telling her if she what funds (ETH, PTI) she needs to upload a video, and where to get these funds if she does not have them.
1. When preconditions are met, creator inputs lots of data (title, ownership, lenght, description, monetization model) and selects a raw file, clicks send.
1. Portal writes the data of the file (not the raw file itself, of course) to the blockchain, to the **`Video.sol` registry**.
1. Portal spins up an **local  IPFS node** (if it had not done so), uploads the raw file, and receives a hash `rawHash`
1. Portal sends a message over the `paratii-protocol` to the **transcoder** with a request to transcode 
 `rawHash`. It also sends a corresponding payment for the transcoding on the blockchain. [2]
1. The transcoder checks the payment. 
1. If the payment is not right, the file is corrupted, or some other error occurs, the transcoder sends an error message over the `paratii-protocol` to the Portal, which will inform the user.
1. If, instead, all is well, the transcoder downloads the file at `rawHash`, and starts transcoding. When transocding is done (this may be _much_ later_), a new hash `ipfsHash` with  the transcoder will a) send a message over teh `paratii-protocol` to the Portal that transcoding was successful and resulted in `ipfsHash` and b) the transcoding service will register the `ipfsHash` on the `Videos.sol` registry [3]
1. The transcoder now requests Portal sends a message over the `paratii-protocol` to the "Pinner" to pin `ipfsHash`. [4] [5]


## Notes

[1] In a future iteration, the centralized transcoding service may be replaced by an (open) network of transcoders, or with an integration with LivePeer)

[2] Do we need the paratii-protocol here? Can we communicate over the blockchain instead? Or should we, instead, not pay on the blockchain, but send a check over the paratii-protocol?

[3] The `ipfsHash` must be written to the blockchain by the transcoder, because the Portal will typically have gone away (transcoding takes up an amount of time in the order of the length of the vid). This presents a problem: how does the transcoding service obtain permission to write to the Videos.sol registry? There are many schemes possible, the most elegant would be that if the portal could somehow send (offchain) a token that gives the right to one single write of to that particular record.w

[4] In the current iteration, pinning is done by the transcoding service, so all next steps are not part of the first iteration. In "The Future", this whole "pinning" part should be taken care of the by fileCoin protocol. An open question regards the payment for this pinning - which depends on the protocol used (For example, the payment comes from the portal, will probably be locked in some onchain contract or payment channel, and then, on a tit-for-tat basis, be paid out to the pinner for the duration of the pinning period.. )

 

