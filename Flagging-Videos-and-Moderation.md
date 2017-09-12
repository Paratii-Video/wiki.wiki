# Paratii Flagging System

## Purpose

This serves as a system designed to determine when, how, and under what circumstances a video can be flagged. We also outline the jurisdiction process and rewards and penalties associated with good and bad voting.

## Background

Users who can upload videos to the Paratii system may do so for malicious reasons. Examples of bad content include:

- Copyright infringed content
- Illegal content*
- Hateful content

*Illegal content may have to be modified to include only content illegal in certain countries since what is illegal in one country is not always illegal in another. 

In a basic flagging system, users are allowed to flag a video for violation of terms of an agreement assumed when posting the video. Normally, any identity on the system can vote in this manner. When some threshold of flags has accumulated for the video, the video is sent to a set of moderators who decide whether the video warrants removal. 

Moderation is completed in a similar manner to flagging. After N moderators have voted the same way, the decision is made and no further moderators are offered a vote. 

However, as with reputation, users can employ sybil attacks to exploit this system for malicious intent. We will use potential attacks to outline constraints on the system.  

## Sybil Haze Attack

Users can team up to haze a single user by always flagging their videos. This generally is a known problem on with popular video sharing platforms like YouTube. We can mitigate the possibility that a group of users is a rogue swarm of sybil identities in two ways.

### Separate Flaggers from Evaluators

We can limit possible motivation for abuse by requiring a separation between flaggers and evaluators. We can start with a requirement that anyone who flags a video is ineligible for moderating it. 

This will eliminate some obvious conflict of interests, but it will not account for the possibility that fake accounts collaborate into two groups: Those that flag and those that moderate. This boils abuse protection down to two problems: controlling who flags and who moderates. 

We can further restrict the moderator group to users that haven't viewed any of the same videos that the flaggers have viewed. This can help mitigate the possibility of social ties between flaggers and moderators. In the even that there are no users that have not viewed any of the same videos that the flaggers have viewed, moderators can be randomly drawn according to preference to those that have viewed the least number of videos in common with any of the flaggers. Alternatively, moderators could be drawn probabilistically with preference to users who have viewed the least number of videos in common with the union of all the videos seen by all the users that flagged the video in question. 

### Random Moderator Selection by Reputation

Moderators should be randomly selected to evaluate each flagged video. Moderators with higher reputation should be selected more often than those with a lower reputation. It is natural then to devise a system in which moderators are selected with a probability given by the proportion of the total reputation in the Paratii system that the moderator holds.

We can also impose an artificial lower cutoff on the reputation for someone to be selected as a moderator. This will prevent large numbers of fake identities with low reputation from potentially dominating the moderator pool (different ones would always be selected, but if there's enough of them, they could cumulatively have a reputation on the order of the best "good" users). 

Moderators could be given the option of voting or choosing to defer their vote. If they vote the same way as the other participants, they can be rewarded with reputation. If they don't, they will lose some reputation. If they defer, they should also lose some reputation, but less so than if they voted out of accordance with the other moderators. 

If moderators with more reputation are proportionately asked to moderate more and lose some reputation if they don't participate, this acts in some sense as a natural "tax" system in which users with disproportionately high reputation necessarily need to continue to exercise their reputation for good or lose it until they are endowed with a suitable level of responsibility.

### Mathematical Analysis of Moderator Incentives

Moderators should be given a reward X for voting with the majority, and a penalty Y for voting against the majority. They can further be hit with a penalty Z for deferring their vote. 

Let's assume the next moderator scheduled to vote assigns a probability P that someone would vote to have the video deleted, and the system requires N votes of the same nature to end the voting sequence.

The moderator computes a probability <img src="http://quicklatex.com/cache3/5b/ql_3d7568f49d7d2fb8cd1d89cee853925b_l3.png"> that the video will be deleted given they vote to delete the video, <img src="http://quicklatex.com/cache3/99/ql_a38bd6a42c0f554889af7a670827fe99_l3.png"> that the video will be deleted given the moderator voted to save the video, <img src="http://quicklatex.com/cache3/4d/ql_80a905a9e51bf3f710daaba2ac079d4d_l3.png"> that the video will be saved given the moderator voted to delete the video, <img src="http://quicklatex.com/cache3/7e/ql_7df0de9bdf776511239c9d44ad03c97e_l3.png"> that the video will be saved given the moderator voted to save the video, <img src="http://quicklatex.com/cache3/20/ql_0155d4cceedc6c5e5cc3d527b6bdaa20_l3.png"> that the video will be saved if they defer, and <img src="http://quicklatex.com/cache3/82/ql_864894881addcf8ddcf036a92c019282_l3.png"> that the video will be deleted if they defer. 

The moderator is interested in the probability that they will vote with the majority. Assuming the probability that someone will vote to delete the video is <img src="http://quicklatex.com/cache3/b7/ql_5d7e25f271bb62b9ae1446313e9b5bb7_l3.png">, the moderator would choose between voting to delete the video and passing. The expected outcome of voting to delete the video is:

\
<img src="http://quicklatex.com/cache3/42/ql_12d749b58fc362ba905c464e7aacd542_l3.png">

For the moderator to defer, <img src="http://quicklatex.com/cache3/fd/ql_345bc1468a95b192515fe1c9da6d16fd_l3.png">.

\
Note that <img src="http://quicklatex.com/cache3/7e/ql_71198987b7c412da69e2b3a79baf8e7e_l3.png">.

\
<img src="http://quicklatex.com/cache3/1f/ql_b7cfeb56618bb739af57cdb728e65c1f_l3.png">

\
Solving for <img src="http://quicklatex.com/cache3/5b/ql_3d7568f49d7d2fb8cd1d89cee853925b_l3.png"> would suffice.


### Stake Reputation for Bad Flagging

Now that we have a system for assuring no conflict of interest between moderators and voters, we need to punish accounts that flag unnecessarily (effectively DDoSing the system). We can do this by first having a stake of reputation in their vote. This stake should be some proportion of their own reputation to be sure extremely reputable voters are affected. The potential gain can also be proportional to their reputation, but this is not strictly necessary. In this sense, someone can gain or lose reputation *exponentially* by flagging videos. This is an appropriate scale of loss and reward since someone should not go flagging videos often, but it's a strong statement when they do.

#### Conserved Reputation

If Paratii uses a "conserved reputation" system, then the flaggers' staked reputation can be transferred to the uploader if the moderators decide to keep the video, and transferred from the uploader to the flaggers if the moderators decide to remove the video. 

If the moderator defers voting, their reputation penalty can be evenly distributed amongst all the moderators that do vote (a new moderator should be selected in place of the old one to maintain a constant number of moderators for each judgment). In this system, moderators have a nonzero probability of receiving a reward from participating in the system should they be taking a task someone else didn't want. If numerous moderators refuse to partake in voting, then the sum of their reputation penalties will be redistributed amongst the moderators that finally do decide to vote.

### Problems with Sample Biases

There could potentially be constraints on the potential for a moderator to be selected. For instance, one could potentially prevent bias by only selecting users who have never seen the video in question to moderate it. This could, however, produce new a bias in the sample pool if the flagged videos become high profile. It is likely best to keep a random sample of potential users that are certainly *not* bots.

### Minimum Reputation, Badges, and Further Development

Much like in stack overflow's system, we can assign users "badges" based on their reputation awarded during the course of their participation in the Paratii system. For starting, a single that represents an eligibility for flagging and "moderator duty" should be sufficient for sifting out bots and requiring users who carry weight incur a larger proportion of responsibility for keeping the system maintainable. 

## Multiple Levels of Arbitration

Like Aragon network, Paratii could implement multiple levels of arbitration into their flagging system. A video marked for deletion after moderation could be placed in a limbo state in which the uploader has 24 hours to file an appeal using some additional reputation (or PTI) as stake. It does not matter how much is put at stake, just that they are wagering more than before and there is a finite number of times they can appeal the decision. These conditions respectively eliminate attacks in which a user appeals and hopes for a statistical fluke because they have nothing to loose and eliminates an attack in which they appeal indefinitely with no consequences.

## Multiple Reasons for Flagging

Users could have the option of flagging videos for more than one reason. This could include:

* Pirated content
* Misleading description
* Illegal content
* Hateful content

When a certain number of flags accumulates for a particular reason, moderators would be drawn and asked to confirm the video violates that specific term.

### Important Aspects and Summary

#### Essential

* Flaggers should stake a proportion of their reputation in their flag.
* Moderators should be selected with a probability given by the proportion of the total reputation they own amongst the pool of all users.
* Moderators should have a minimum threshold of reputation to ensure they are not bots.
* Flaggers should have a minimum threshold of reputation to ensure they are not bots.


#### Optional

* Moderators are penalized from not participating when selected
* Staked reputation of flaggers goes to uploader if the moderators vote against removing the video.
* Multiple levels of arbitration