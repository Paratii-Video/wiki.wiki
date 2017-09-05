# A Multivariant Reputation System

We want to be able to reach a decentralized consensus on content quality and the association of tags with it.

For the purposes of Paratii, reputation can be thought of as how representative a user's decisions are of other users of a given system. This can naturally justify why one user's vote should be weighed more than another's. If one user can be thought of as twice as representative of other users, their vote should carry twice as much weight. 

Reputation can be acquired by consistently acting in way that best represents the rest of the community. 

## Background

All content posted in Paratii has the following fields:

 - **Tags**: A series of UTF fields associated with each video entry. Users can choose existing ones or create their own.
 - **Up/Down vote**: An up vote denotes positive feedback from the viewer, while a downvote denotes negative feedback from the viewer.

A _naive_ system would allow users to vote arbitrarily and weigh them all equally. This system remains vulnerable to a sybil attack in which a user creates a swarm of fake identities to vote together. Reputation provides a means of assessing the odds a given vote is representative of the general community, and can be integrated into a reward system.

A vote should require some risk on the part of the voter and potential for reward. If they vote in a manner aligned with the consensus, they get rewarded with reputation. If they don't, they are penalized. The mathematical nature in which users are rewarded or penalized should be determined with care and ideally be representative of some overarching philosophy.

## Constraints Given Attack Vectors

The reputation change of the current and previous voters should be completely determined by the current and previous voter reputations at the time of voting. Optionally, one could incorporate their current reputations as well.

In this section we outline a series of increasingly complex attacks on a decentralized reputation system and describe how to mitigate each of them with correspondingly sophisticated reputation schemes. 

The adversary's objective is to reap the benefits of producing highly valued content without actually producing highly valued content. The most vulnerable and commonly exploited aspect of decentralized networks is the sybil attack, in which the adversary creates and directs a swarm of fake identities to behave like an approving crowd.

To illustrate the most trivial attack on Paratii's video sharing service, let's briefly discuss the notion of someone voting for their own video. In this instance, someone uploads a video, upvotes it, and proceeds to profit off of their increase in reputation. This is obviously disallowed and has little real world effect, but this is the effect we are attempting to thwart in its simplest form. Identities come and go on a decentralized network, and this makes it difficult to monitor interactions, create a consistent notion of reputation, and create incentives that reward people of altruism. 

### First Order Sybil Attack

In the most basic sybil attack, an adversary would create an identity that uploads a video and a swarm of identities that upvote that same video. The content producing identity is rewarded for producing good content while the voting identities gain reputation for voting together. 

The first order sybil attack can be immediately generalized into a network of identities that upload content and upvote each others content.

#### Proposed Nonsolution: Non Free Identities

If Paratii wanted to act as an oracle for bad content, this would be an obvious way to collect necessary funds to justify the time it will spend reviewing content. 

Aside from making Paratii more like YouTube and similar video sharing ancestors, the user could always find some some number of identities to create for which they would gain more profit uploading and upvoting videos than it costs to create more identities. The reason is if we call <img src="http://mathurl.com/22kf4dt.png"> the profit per upvote per video, and <img src="http://mathurl.com/32qch9w.png"> the cost of creating a new identity, the cost of creating <img src="http://mathurl.com/32h6522.png"> identities is <img src="http://mathurl.com/ycfcpuvz.png"> and the profit of having them all upload a video and upvote that video is <img src="http://mathurl.com/ybqxg5d8.png"> (we assume there is already a rule against an identity voting for its own video, which is why it isn't <img src="http://mathurl.com/y9b6pq6s.png">). We can always find an N such that <img src="http://mathurl.com/ya3p9pep.png">, namely <img src="http://mathurl.com/ybmxaxt7.png">.

#### Proposed Solution: Sacrifice Reputation to Vote

As proposed in the Backfeed protocol, sacrificing a nonzero reputation <img src="http://mathurl.com/y9dovst9.png"> to vote would suffice to prevent an attacker from directing a swarm of fake identities voting together since the fake identities would have to acquire reputation in a nontrivial way. This then raises the question of how users acquire reputation. 

We outline two approaches to this.

##### Nonzero Initial Reputation and Reputation from Uploading

Users could, for example, be initially given "the benefit of the doubt" and awarded enough reputation for a small number of votes. In this case, we must be careful that they earn less reputation voting together than they lose casting their initial votes.

If a voter's reputation changes by <img src="http://mathurl.com/y9zb5baf.png"> per vote in perfect accordance with all other votes, gains <img src="http://mathurl.com/6bz4xn2.png"> reputation per upload, gains <img src="http://mathurl.com/lzhndgq.png"> per upvote on their upload, we want to ensure that 

<img src="http://mathurl.com/y7g7h5o3.png">

so the profit gained from the voting fake identities is less than the cost of using them to vote on an upload.

The user can bootstrap reputation by uploading valued content. The first voters are then going to be early adopters who set forth a precedent for what makes for good content by voting it up, and thereby awarding the uploaders reputation that allows them to vote for other videos.

#### _Proposed Solution: Voters Cannot Surpass Uploader Reputation_

This technique can be used in conjunction with any other approaches. In essence, it prevents malicious users from bootstrapping reputation by creating fake identities that only interact with each other by requiring the uploader have more reputation than the voter for the voter to earn reputation by voting on the video. Users may still lose reputation by voting on a video.

Alternatively, one can take any reward function and rescale it to cap at the reputation of the uploader. One could, for example, send the initial calculation of reputation earned through a sigmoid function and multiply by the reputation of the uploader. 

## Haze Attacks

In this situation an attacker does not care about their own reputation, and only seek to target a single user out of malice. They repeatedly downvote or flag the user's videos to decrease their reputation. They may accomplish this with the help of a swarm of fake accounts.

Flagging and jurisdiction will be covered in a separate page.

### Proposed Solution

Users must be limited in how much reputation they can lose from having their videos downvoted. This should happen in the same manner. This can be a percentage of their total reputation should none of their videos have been downvoted, and can asymptotically approach this percentage as more and more videos are downvoted. 

The question is then at what rate it should approach this percentage. If a user has a large following, one would expect a large number of videos downvoted, so the number itself cannot be the correct metric. Indeed, if we look at the percentage of all votes that were downvotes for this user, we can easily use this as a sliding scale that rescales their reputation by a factor. If a user has R reputation, <img src="http://mathurl.com/ycnljlno.png"> staked in downvotes of their videos, and <img src="http://mathurl.com/yc964emc"> staked in upvotes, then their reputation will be decreased by the following amount due to downvotes.

<img src="http://mathurl.com/ydall5ds.png">

for downvotes. <img src="http://mathurl.com/yemlmqa.png"> is an arbitrary number between 0 and 1 that serves as a limit to the percentage of their reputation that can be lost due to penalization for downvotes on their videos. 
## Possible Cost and Reward Functions
In this section we outline possible cost and reward functions for voting. The Backfeed protocol is an obvious choice. Comments from @Jelle are much appreciated. The **_cost function_** is the change in reputation incurred from the voter and all previous voters by the act of voting.

### Backfeed

In the Backfeed protocol, we use a cost function, d given by the following formulas.

For the most recent voter of k votes, the new voter loses some reputation, <img src="http://mathurl.com/yclwybyy.png"> proportional to their current reputation:

<img src="http://mathurl.com/yczelowm.png">

Where <img src="http://mathurl.com/y9nt2jys.png"> is the reputation of the most recent voter, <img src="http://mathurl.com/y72calut.png"> is an arbitrary rescaling, <img src="http://mathurl.com/y7jncv3g.png"> is the sum of the reputation of all users who voted on this tag, <img src="http://mathurl.com/ycknqtp8.png"> is the sum of all the reputation of all the users who voted in the same way as the most recent vote, <img src="http://mathurl.com/yajnqbx.png"> is the sum of all reputation of all voters in the system, and <img src="http://mathurl.com/827tag.png"> is the skewness of the payout distribution for each value of reputation. We can always choose a distribution so <img src="http://mathurl.com/827tag.png"> is 1 or 0, which makes for easier analysis. 

We consider modifying this for <img src="http://mathurl.com/ycv6w55k.png"> to lessen the penalty for late voters.

<img src="http://mathurl.com/yc279car.png">

For previous voters:

<img src="http://mathurl.com/y6u3j52e.png"> if they voted differently from the most recent voter, and otherwise <img src="http://mathurl.com/y92gyqk5.png">, where <img src="http://mathurl.com/y7yzbo3f.png"> is the <img src="http://mathurl.com/y9hkd5uh.png"> user's reputation, and <img src="http://mathurl.com/ycknqtp8.png"> is the reputation staked in the most recent voter's vote (including their vote).

This can be summarized as "the new voter loses a proportion of their reputation, possibly less so if they vote like other people, and all previous voters who voted the same way gain reputation proportional to the contribution of their reputation to the total reputation staked on that vote.

#### Uploader Reputation Ceiling

To prevent a swarm of fake identities from bootstrapping their reputation from scratch, we can either not grant them any increase in reputation if their reputation is already greater than that of the uploader, or continuously rescale their increase in reputation such that it infinitesimally approaches that of the uploader. In either case, we would map the cost and reward functions through a nonlinear function. 

In the case of a hard cutoff, we can leave the cost function unaltered when it will not boost the voter's reputation higher than the uploaders, and otherwise set the voter's reputation equal to the uploader's reputation.

#### Rescaling Reputation Boost From Voting

As long as we're cutting off the reputation of the voter to never surpass that of the uploader, we can rescale the reputation gain from voting on each video so if the voter gains no reputation from any other sources, their reputation will asymptotically approach that of the uploader. The reputation gained can be rescaled by a factor equal the difference between the voter's reputation and the uploader's reputation, divided by uploader's reputation. This fraction will between 0 and 1 and always readjust any cost function so a voter's reputation that starts below an uploader's reputation can never increase higher that uploader's reputation because of their vote.

### _Page Rank and Smart Contract Dispersal_

In this section we propose a different approach in which reputation is represented by tokens transferred between users upon upvoting.

Google's Page Rank was originally designed as a form of decentralized measure of reputation for peer review publications. It became the no famous search engine by applying the same technique to rank web pages based on how often the reference other webpages. This can be adapted to an arbitrary decentralized reputation system. 

Say we have a contract that all users sign that distributes tokens that represent units of reputation to all users. These can, perhaps, be PTI tokens. At set time intervals, the PTI redistribute themselves from each user to the users who uploaded the videos they've liked. If the user has liked more videos than uploaded videos others have liked, they lose their reputation at this cycle. But the moment the upload a video that others like, reputation flows into their account. 

Since reputation is conserved in this system, no set of fake accounts can bootstrap reputation by voting for each other. Any reputation they cumulatively had is redistributed amongst their fake identities but never created nor destroyed. 

~~Reputation could be safely awarded at the creation of an account in an arbitrary manner too because they can't gain reputation by voting. Reputation can be awarded too for uploading. As long as interactions conserve reputation, this system works.~~ We cannot just award reputation for creating an account since this leads to a sybil attack in which someone creates a series of fake accounts to acquire reputation distributed over many fake accounts. They could then even combine the reputation into one large pool. Users would have to upload a video to gain some reputation for voting from the votes of other users.

Reputation tokens can be embedded as smart contracts that are written to automatically transfer wallets at a predetermined time. It might be wise to have a dual token awarded in return so users gain something from upvoting videos. These tokens will flow in the direction opposite to reputation tokens. That is, they will flow from addresses of uploaders who have been upvoted into the addresses of user who upvoted their videos.

This is a stable system and should be considered further since it is naturally decentralized and should lend itself to a smart contract code. 

### Large Reputation Holders

Ideally, reputation should be earned fairly due to a sound self consistent system. However, we consider a taxation system in which users with a large proportion of the network's reputation, might be required to make a mandatory tax donation back to the network. Care should be taken to avoid gaming this system. The user should not know when they would be taxed, so this should probably happen in a probabilistic manner but with a deterministic formula--so everyone knows what they signed up for, but they'll have an increasingly high probability of being taxed as they grow more powerful. This prevents powerful users from riding close to a taxation threshold but never passing it. 