# Debt, Credit, and Hubs

The average use case intended for the Paratii player is to have it embedded in webpages and applications, which brings up the matter of anonymous users - those who haven't and might not ever want to register as a new user in Paratii. Here we outline possible means to allow accounts (common users or publishers) to accrue debt, and others to gauge their creditworthiness. The objective is to let users "aid" in serving content to their anonymous counterparts, which may sometimes "drain" their account by not signing up.

## Purpose

A typical newcomer will want to watch a video before they sign up or make some kind of account. However, the content provider sharing the video stream will need to exchange tokens for a video stream. We may want to allow users to accrue token debt so they can serve anonymous users to encourage new users to sign up.

## Credit Worthiness

Ultimately, we need users to have enough invested in their accounts that they probably wouldn't want to "defect" and lose their accounts. Thus we could have some notion of credit in which users are allowed to borrow tokens from each other or the PTI redistribution pool and have some metrics that could be used to determine their creditworthiness.

We first establish possible metrics for creditworthiness. These factors include:

- Age of account (T)
- Total PTI stored in account (X)
- Total current debt (D)
- Reputation (R)
- Total amount of loaned money returned (H)

We would almost certainly want to keep a running history of all of these metrics throughout the existence of the user's account so a potential lender can inspect statistics pertaining to the user's account. A potential lender will first attempt to mitigate risk, then try to maximize returns on investment (ROI).

Note that with these quantities, we can derive rates by dividing by T. There are some other potentially useful metrics:

- Net worth: W = X - D
- Projected net worth after time T': W' = W(1 + T' / T)

We can then use a set a means of allowing debt to the PTI redistribution pool or allow users to make their own conclusions and introduce peer to peer lending. These are of course not mutually exclusive options, and would likely complement each other well.

## Sample Lending Strategy for the Redistribution Pool

Here we illustrate a sample lending strategy that could be used by the PTI distribution pool. Since the redistribution pool isn't primarily trying to make a profit, it could serve as a starter lending agent for newcomers. We just want to help new users participate in the system without devaluing it by defaulting on small loans.

Since the redistribution pool will likely be for new users without an established credit history, we can loan according to account age. We might quantify our objective to maximize the total amount paid back and charge an interest rate based on the expected probability of defaulting such that the expected return is zero.

For a simple model, we want to make a loan to an account of age T with no history and a net worth of W PTI stored in the account. To help simplify calculations, we can first operate under the assumption that doubling the amount of PTI in an account is just as likely to mitigate risk as doubling the age of the account. In this case, we can combine T and W with the following quantity:

![Predictive quantity, P](http://latex2png.com/output//latex_ede79174bf7100330bc63777dd02030c.png)

Here we define the predictive parameter, P, as the sum of each net worth W, multiplied by the time the user had that net worth before it changed due to a new transaction. For example, if a user had a net worth of 7 PTI for 4 minutes, then earned a PTI token and had a net worth of 8 PTI for 5 minutes, you'd have P = 7x4 + 8x5 = 68 PTI minutes. The unit of time isn't important for this metric as long as it's used consistently. In the above equation, we assume N transactions took place. This product effectively provides our measure of investment the user has made in the Paratii system in terms of time and money.

We can make another simplifying assumption and say the probability of defecting, Q, will decrease exponentially with the predictor P.

![Rate of default](http://latex2png.com/output//latex_e0b3a76f8dbf4fb45153d74176b2c53d.png)

It is important to note that in practice, one may have more than one predictive parameters, but we are trying to work with a simple model to start.

Now, as we make loans, we'd update the values of *a* and *b* to fit the curve and determine how likely users actually are to default on their loans. This can be done using a [standard least squares approach](http://mathworld.wolfram.com/LeastSquaresFittingExponential.html)

Let's say we want our expected returns to be zero on average (since the Paratii avatar is supposed to just supply liquidity). Given a probability of defaulting, Q, and interest rate I, we'd obtain the following expected return.

![Return on investment](http://latex2png.com/output//latex_312836d596015211bdb6b00b66c75df3.png)

Solving for I, we obtain

![Interest Rate](http://latex2png.com/output//latex_c744d354ea6de0554d7226aaa0c46354.png)

So we now have a formula for the interest rate we can charge given a calculated probability of defaulting Q. Q is in turn calculated according to our exponential distribution with parameters *a* and *b* which are continuously updated to match the data collected as users actually pay off their loans or default.

The final question is how to mitigate risk. As the system stands, a new user could ask for all the Paratii tokens in the redistribution pool, get them with an enormous interest rate, and just spend them on something and close the account.

We can start by limiting the number of tokens taken out in the loan to the user's current net worth divided by the interest rate, W/I. Within this philosophy, the worst case for the debtor is they lose their net worth (or are forcing them to spend it), and the worst that can happen to the lender is lose the same amount in a loan. We could similarly offer the loan a period of time up to the age, T, of the account. The user will always have at least as much time invested the account as the lender spent waiting on a return.

## Sample Lending Strategy: Peer to Peer Maximize Returns

We can take a similar approach to the Paratii Avatar lending system to maximize profits for a lender with a peer to peer lending system. Instead of setting the expected return on investment equal to zero, we set its derivative equal to zero.

![Maximize Returns](http://latex2png.com/output//latex_955aab730b93e86048fb052cfc8e3782.png)

Then we solve for the interest rate as a function of the odds of defecting.

![Interest Rate](http://latex2png.com/output//latex_8c96bb550df624bc1fa53b2d4f6862fa.png)

The constant C is arbitrary can be adjusted to maximize the number of users that take out loans in the first place.

### Sybil Resistance

A nice property of the predictor P is that it is very Sybil resistant. If a user creates a swarm of fake identities, there is no way for them to increase P by taking out loans to each other and paying off those loans since debt history is not used.

#### Fake identities that interact with each other

An easy way for fake identities to defraud a reputation system is for them to interact with each other in such a way that they mimic a history of being rewarded for good behavior by other users. In this section, we prove this impossible given the proposed credit system. 

There is similarly no way for them redistribute their wealth in such a way that P for one identity is greater than the sum of the P values for all the fake identities before the transaction.

Proof:

Assume two identities have predictors P1 and P2 at a certain point in time. We consider two scenarios. In Scenario A, the identities do not interact with each other. In Scenario B, identity 1 gives identity 2 N tokens. 

In Scenario A, the two identities' respective predictors at time t later will be P1+tX1, and P2+tX2, where X1 and X2 are the current account balances of the two identities. In Scenario B, we have P1+t(X1-N) and P2+t(X2+N). Note that the sum P1 + P2 remains the same in both scenarios. Since there is no way to merge resources in such a way that the P value of one identity comes out to be greater than the sum of the P value of all available fake identities, the user will have gained (and lost) nothing from dividing their time and resources into managing multiple identities.

#### Fake identities ask for credit first

Another attack on a credit system might include a swarm of fake users who ask for credit and combine their loaned money for more money than the user could have gotten with only one identity. Since time is not transferable, the user cannot gain more time with the loan by using fake identities. Similarly, if the user splits his or her time earning tokens for several accounts rather than focusing on one, they could either combine the tokens earned for the fake accounts to earn a higher credit limit or get the highest loan possible on each account. Either way, a user that spent 1/4 their time managing four accounts to gain 1/4 the tokens they could have earned with one can either use each fake account to receive for 1/4 the loaned money they could have received for one account or pool the tokens and receive at best exactly what they would have gotten had they stuck with on account from the start.

It is worth noting that if there is a way to earn tokens passively, this system can be defrauded since the user would be better off creating several accounts to earn tokens passively in parallel than using just one account. However, we should generally assume that part of what gives tokens their value is that they require some effort to obtain. The point here is that it does not matter how they are distributed. 
