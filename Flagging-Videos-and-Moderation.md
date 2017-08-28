# Paratti Flagging System

## Purpose

This serves as a system designed to determine when, how, and under what circumstances a video can be flagged. We also outline the juristiction process and rewards and penalties associated with good and bad voting.

## Background

Users who can upload videos to the paratii system may do so for malicious reasons. Examples of bad content include:

- Copyright infringed content
- Illegal content*
- Hateful content

*Illegal content may have to be modified to include only content illegal in certain countries since what is illegal in one country is not always illegal in another. 

In a basic flagging system, users are allowed to flag a video for violation of terms of an agreement assumed when posting the video. Normally, any identity on the system can vote in this manner. When some threshold of flags have accumulated for the video, the video is sent to a set of moderators who decide whether the video warrents removal. 

However, as with reputation, users can employ sybil attacks to exploit this system for malicious intent. We will use potential attacks to outline constraints on the system.  

## Sybil Haze Attack

Users can team up to haze a single user by always flagging their videos. This generally is a known problem on with popular video sharing platforms like YouTube. We can mitigate the possiblitiy that a group of users is a rougue swarm of sybil itentities in two ways.

### Separate Flaggers from Evalutators

We can limit possible motivation for abuse by requiring a statistical separation between flaggers and evaluators. We can start with a requirement that flaggers must never be moderators (those that evaluate whether a video should be removed due to flagging).

This will eliminate some obvious conflict of intrests, but it will not account for the possibility that fake accounts collaborate into two groups: Those that flag and those that moderate. This boils abuse protection down to two problems: controling who flags and who moderates.

### Random Moderator Selection by Reputation

Moserators should be randomly selected to evaluate each flagged video. Moderators with higher reputation should be selected more often than those with lower reputation. It is natural then to devise a system in which moderators are selected with a probability given by the proproportion of the total reputation on the Paratii system that the moderator holds.

We can also impose an artificial lower cuttoff on reputation for someone to be selected as moderator. This will prevent large numbers of fake identities with low reputation from potentially dominating the moderator pool (different ones would always be selected, but if there's enough of them, they could cumulatively have reputation on the order of the best "good" users). 

Moderators could be given the option of voting or chosing to defer their vote. If they vote the same was as the other participants, they can be rewarded with reputation. If they don't, they will lose some reputation. If they defer, they should also lose some reputation, but less so than if they voted out of accordance with the other moderators. 

If moderators with more reputation are proportionately asked to moderate more and lose some reputation if they don't participate, this acts in some senes as a natural "tax" system in which users with disproportionately high reputation necessarily needs to continue exercise their reputation for good or lose it until they are endowed with a suitable level of responsibility.

### Stake Reputation for Bad Flagging

Now that we have a system for assuring no conflict of interest between moderators and voters, we need to punish accounts that flag unnecessarily (effectively DDoSing the system). We can do this by first having a stake of reputation in their vote. This stake should be some proportion of their own reputation to be sure extremely reputable voters are affected. The potential gain can also be proportional to their reputation, but this is not strictly necessary. In this sense, someone can gain or loose reputation *exponentially* by flagging videos. This is an appropriate scale of loss and reward since someone should not go flagging videos often, but it's a strong statement when they do.

#### Conserved Reputtaion

If Paratii uses a "conserved reputation" system, then the flaggers' staked reputation can be transferred to the uploader if the moderators decide to keep the video, and transferred from the uploader to the flaggers if the moderators decide to remove the video. 

If the moderator defers to vote, their reputation penalty can be evenly distributed amongst all the moderators that do vote (a new moderator should be selected in place of the old one to maintain a constant number of moderators for each judgement). In this system, moderators have a nonzero probability of receiving a reward from participating in the system should they be taking a task someone else didn't want. If numorous moderators refuse to partake in voting, then the sum of their reputation penalties will be redistributed amonst the moderators that finally do decide to vote.

### Problems with Sample Biases

THere could potentially be constraints on the potential for a moderator to be selected. For instance, one could potentially prevent bias by only selecting users who have never seen the video in question to moderate it. This could however produce new a bias in the sample pool if the flagged videos become high profile. It is likely best to keep a random sample over potential users that are certainly *not* bots.

### Minimum Reputation, Badges, and Further Development

Much like in stack overflow's system, we can assign users "badges" based on their reputation awarded during the course of their participation in the paratti system. For starting, a singl that represents a elidgablility for flagging and "moderator duty" should be sufficient for sifting out bots and requriing users who carry weight incure a larger proportion of responsibility for keeping the system mantainable. 

### Important Aspects and Summary

#### Eseential

* Flaggers should stake a proportion of their reputation in their flag.
* Moderators should be selected with a probability given by the proportion of the total reputation they own amongst the pool of all users.
* Moderators should have a minimum threshold of reputation to ensure they are not bots.
* Flaggers should have a minimum threshold of reputation to ensure they are not bots.


#### Optional

* Moderators are penalized from not participating when selected
* Staked reputation of flaggers goes to uploader if the moderators vote against removing the video.