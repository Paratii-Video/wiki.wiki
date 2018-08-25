**⚠️ Warning: speculative ideas ahead**

# The problem

Sybil attacks. Attackers have incentives to create "fake" users and views. For example:

 * Creators get rewarded on the basis of the quantity of views, they gain by creating fake views. 
 * The ideas we are bouncing around about bootstrapping and "lending": if we give anonymous users a "microloan" of PTI to spend on bootstrapping the download process. The attack would then create many false accounts, get the microloans, and "fake" the spending
 
This is not a problem that can easy be solved by a single algorithm. Fraud detection is difficult because attackers can adapt and will evolve. 

It is also a problem that is aggravated by the fact that we are making an open source project running on the blockchain: whatever our sybil-detecting mechanism is, it will be known to the attacker, and so more easily attackable. 

We have bounced around different ideas, but they all presupposed that Paratii should find an algorithm/method/system to detect click fraud that is as good as possible. (I say "as good as possible", because the absolute problem is basically unsolveable: it will be impossible to distinguish with 100% accuracy a "real" from a "fake" user. Instead, the base line is a good percentage - say between 60-80% of the counted views are "real")

Here is another idea:

# A market for views

What we do is put _all_ views that are reported by our players on a market, and thereby have the the market compete for solutions for sybil/fraud detection rather than trying the solve the problem by ourselves. 

The market will offer a large and various "pool" of user views for sale, ranging from anonymous probably-bot-nets to registered users that have an email and a profile pic and a known history. 

For these last type of users, we (could imagine) ask them for more personal info. (This can be on an opt-in basis, we can pay them for giving these data, etc)). So for a small (?) part of users we do have ome demographic info. 

The core Paratii system is not concerned about fake users. Instead, the problem of detecting fake users is pushed further down the line, to a market in which "bundlers", who can, **depending on the use case and the purposes** try to filter out bad cases or not. 


 * For example, in the ad market there are bundles of views for sale. This market is open, in the sense that anyone can create bundles and try to sell them. These bundles may be of different types, both in quality as well as specificity: 1000 "registered female users in age group 30-39" will have a differet price then "1000 registered or anonymous users that have IP addresses in a range of XY". It does not matter much for this market if the sybil rate is very high (say 99%), it just means that a bundle of 1000 arbitrary views will be very cheap (because you are basically buying sybils). What matters instead is that the system provides enough information to create high-quality bundles.

 * Similar for the "bootstrapping microloans". A lender here has a a market on which anonymous new users are on offer - but the lender will have some information about this new anonymous user: perhaps a referral link, perhaps an IP address, the video he is watching, the timing of the view... the lender can do a risk analysis on the basis of this profile, and decide to grant or deny the loan, and  if granted, decide on an interest rate corresponding to the estimated risk.

  * (There is one specific case in which our model does presuppose that Paratii itself has a fraud detection mechanism: the "proof of quality" mechanism that decides how much creators get paid from the redistribution pool.)

Basically, it will not be Paratii who will need to find the holy grail of fraud detection. Paratii "Core" will just register any view from any source that behaves like an instance of the paratii playe and follows protocol. Instead, there will different fraud detection mechanisms competing on a transparent open market, in which agents choose/buy the mechanisms that are best for their particular use case.
