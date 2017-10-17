# Publisher Quickstart

Here we outline a minimal software package for publishers to support Paratii's distributed infrastructure with their own available resources, becoming part of "the backbone" of the system, as much as they're willing to. Publishers of any size should be able to easily bootstrap their own video distribution infrastructure that taps into the Paratii network.

The objectives are: 
- (1) to streamline the process for the publisher to begin broadcasting content.
- (2) to decentralise a range of activities that are either too CPU-intensive or insecure to be performed by in-browser nodes;
- (3) to offer an extra source of revenue to publishers and independent producers, allowing them to effectively put "skin in the game" in the form of storage and computing resources;
- (4) (_under consideration_) to polish the system's incentive structure by providing lock-up functions that bond some rewards to staking.

As per the current design of the Paratii system, this package should allow the publisher to do any combination of the following to various extents:

- Cache content and relay it to other users and publishers (earns tokens via file sharing accounting).
- Transcode videos (earns tokens).
- Offer loans via `creditWallet`s that help anonymous or early users bootstrap their usage by covering initial costs (can earn tokens through interest).
- Search for and broadcast relevant content (costs money).

## Storage and Bandwidth

Since Paratii is projected to be completely decentralized, it will be helpful to have volunteer nodes act as relays. The relays can cache popular content and broadcast it when needed. This is very similar to the SWEAR part of the [SWARM whitepaper](http://swarm-gateways.net/bzz:/theswarm.eth/ethersphere/orange-papers/1/sw%5E3.pdf).

Users should be able to customize how much space they want to rent for caching and how much bandwidth they will offer for relaying content and messages through the peer to peer network. 

## Transcoding Videos

Assigning transcoding jobs to distributed agents isn't the toughest of challenges: the issue is to have a system for quality control, that checks the work done or being done by possibly untrusted peers. [Livepeer](https://github.com/livepeer/wiki/blob/master/WHITEPAPER.md) has a protocol and set of economic incentives that make a solid proposal for such.

With distributed transcoding, seeking files among peers poses an extra issue. Deciding a format of video to request is straightforward in a schema where one expects uniform availability (no-brainer: small screen and low bandwidth means you go for a low-res video; a 4k screen on fiber asks for the best). In Paratii's case, one doesn't need only the most suitable format for his client, but also to take into account how many peers around have that specific file.

Storing transcoded replicas of videos would drastically increase the load on the network. However it makes sense for users to lend their CPUs to transcode files they already have stored. In doing so, they will produce a new video with a new hash. 

Requesting clients can can either ping nearby nodes for a proof, consult an index, or follow some statistical assumption, based on a state that's recalculated every time new files/formats are uploaded. Seeking might be an issue on small networks, but on a large enough one, this evens out. Most users will use mid-range resolution, so that'll be the fastest to load; fewer users with decent connections will choose +1080p formats, but they also have higher bandwidth, so they can seed these files faster compared to the average peer in the network.

### Attacking by False Transcoding

An attacker might claim to have transcoded a video when in practice have uploaded completely different content.

LivePeer intends to mitigate this attack by randomly verifying transcoded video segments with TrueBit. This is an expensive processes, and essentially treats TrueBit as a blackbox. However, it may be the most straightforward approch to the problem. 

Alternatively, we could implement a majority rules scenario, where videos are stored according to a unique unhashed identifier that includes the video format. The hash is looked up from this name server and when the network is queried for the corresponding hash, we could implement a "majority rules" scenario in which the most frequent hash returned by the network is taken to be the correct hash. From there, the users that have that hash stored on their system are given the opportunity to procure chunks of that video for the end user. This eliminates the possibility of fake hashes so long as more than 50% of the transcoders for each video are honest.

## Credit Wallets

For an in-depth analysis of Paratii's credit system, see [here](https://github.com/Paratii-Video/wiki/wiki/Debt-and-Credit). We will just go over the concept of a `creditWallet` here for the purposes of allowing others to get started on the network.

Like most scenarios, a lending wallet should come with the prepackaged bundle of settings within the publisher quickstart package. The publisher should be given the opportunity to choose what proportion of ETH and PTI in their wallet can be lent to others and set an interest rate. It should come with a whitelist of addresses which are approved to spend ETH and PTI on. This is to prevent Sybil attacks in which someone takes out loans using fake identities and transfers the loans to a real account, thereby sacrificing the fake identities that default on the loan.

Whitelists may be expanded in time with an expanding [web of trust](https://en.wikipedia.org/wiki/Web_of_trust) as users loan to other users who consistently do not default.
