# Introduction
@aeftimia

## Business Case
@felipegaucho

## High Level Architecture
@aeftimia
bundles access to all decentralised services you need for distributing videos, rewards contributors who run a bundle of services or small contributions, allows upload to this network in convenient/accessible data structures and also monetisation freedom - no one taking cuts + freedom to experiment w/ models 

### Smart Contracts 

# Paratii Protocol
@aeftimia

## Third Layer Protocol
just generally explaining our function of wrapping access to 1st layer (ethereum, ipfs) + 2nd layer (livepeer, else) services and eventually allowing other stuff to be built upon (like a selector of recommendation engines, for publishers; ad DEXs polling the pool of public data for ad bidding; automated AI monetised playlist aggregators and revenue collectors; and so on)

## DSN-Agnosticity

## IPFS

### Swarm

## Metadata Storage

## Traffic data storage: subverting the user data paradigm
(this is by far what we have of less solid, so far. It's about researching Numerai's homomorphic encryption, Brave's anonyze-zkp mechanisms, or even pure zk-snarks, and deriving a way through which we can store user behaviour that's public, serves segmentation purposes, yet is anonymised.)

## A Market for Sybils
(the market that works with the data above =), based on Jelle's text on the wiki)

## Decentralised ad exchanges
(how can 0x relayers optimise for matching bids and orders made over this data? Should we incentivise this, in addition to 0x's native incentives for relayers? Does this make sense at all?)

## A multivariant reputation system
(basically what we have. Can include h a twist, maybe: can publishers deploy reputation systems that work within their domains only? Like, I'm Vice, I'm running a publisher masternode, I want to see who's influent/credible within my domains and content - can I deploy a MiniMe token or a reputation subsystem of my own?)

## Credit System
(the seed is what we have on the wiki, need some simulation on possible values and taking into account harder the fact assessing credibility of unknows might be tougher than what the current model presumes)

## "Publisher" supernodes
(Basically what we have, evolved)

## Pluggable components
(conveying the notion, and specifiyng how, this can be used or not by those who embed the player and run an instance of the protocol - if you think it makes sense)

## Flagging and moderation
(basically what we have)

## Bounty hunting
(Paratii-Video/wiki#1, can use MiniMe tokens for assigning selected reputable users the right to vote)

# Recommendation Engines
@aeftimia
(basically what we have. The reason I put this down here in "pluggable" is because I think of publisher

## Centralized Recommendations

## Decenatralized Recommendations

# Own tokens
(optional. We should study SMTs, and the possibility of allowing publishers to deploy their own tokens on top of the PTI)

# 0x and token abstraction
(general note and mechanism overview of how it's possible to handle these many tokens w/ 0x)

# The PTI token
@aeftimia

## Issuance mechanism
(a good refinement over what we have in the bluieprint, w/ exponentially decreasing issuance - neverending akin to ETH)
## Key cryptoeconomic variables
@felipegaucho

compliment:
- @aeftimia
(basically an exploration along the lines of the spreadsheet and study I sent you)

## On the design of lock-up functions
@aeftimia
@felipegaucho
(on the 20% target for "bonded" PTIs, or whichever value, and where these will be bonded and how)

# The Paratii player
@aeftimia

## Key hierarchy
(if we'll have the scheme we've been talking on /gametheory, BTW this is quite ripe for writing about on the wiki, I think =))

## Handling user info
(specs how the player puts in practice the user behaviour info handling talked about earlier)

## Extensibility
(see clappr.io and explore what developers can build on top of the player, maybe some brief code documentation)

## Example Use Cases
@felipegaucho

## General use flow
@aeftimia
@felipegaucho
![Paratii Flow](design.png)

### Crowdfunding
(examples of how we can allow specific niches to implement their "custom" features - like, whoever shares a crwodfunding video gets 1PTI or a MiniMe for each user that comes and contributes to that crowdfunding project - how to allow for such, I have no idea..)

### Education

### News

# The Paratii foundation
## Purpose and capital allocation
@felipegaucho

## Roadmap
draft:
- @felipegaucho

@aeftimia
@jellegerbrandy

## Governance
@felipegaucho
@aeftimia

## Risks, challenges and future research
@aeftimia

compelement:
- @felipegaucho
- @jellegerbrandy
