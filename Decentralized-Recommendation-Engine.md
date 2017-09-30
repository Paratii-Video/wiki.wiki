# Towards a Decentralized Recommendation Engine

Here we outline a possible decentralized recommendation engine that could be used for a wide variety of purposes such as:

- Recommending Videos to watch
- Recommending Ads for specific users watching specific videos
- Recommending prices dynamically for users and content
- More from the commmunity!

We hope to outline a system that allows the community to build their own recommendation engines at first for Paratii, but ideally for arbitrary tasks as well. We outline two approaches. In the first we stick with neural networks and allow users to both collaborate and compete to contstruct arbitrary neural networks. In the second, users can treat each other as black boxes, and we make no assumption into the underlying nature of how they make predicions. 

# Agents and Data Feeds
The best recommendation engines continuously improve and adapt using feedback from the real world. As summarized in the [OpenAI](https://gym.openai.com/docs/) docs, a recommender, or *agent*, can interact with a subscriber, or *environment*, and receive feedback in the form of an *observation* and a *reward*. Agents adapt to maximize their rewards given their observations. Subscribers may ask multiple agents for recommendations, agents may adapt from feedback from multiple subscribers, and agents may provide multiple recommendations with associated "confidence levels". 

Agents are very general entities here, and may be designed to poll other agents to craft better recommendations. In this case, agents can act as subscribers as well and can work symbiotically within the same ecosystem. This is in contrast to multiple agents being polled by the same subscriber, in which case they compete to produce the best recommendations.

## Application: Recommending Videos
A real life application within the Paratii ecosystem could include a recommendation for what video to watch next. The agent is given the video the user just watched, and must provide the user with a set of videos that the user might want see next. In response, the agent is provided with an *observation* regarding what the user actually chose to watch next, or whether they disconnected and did not watch any of the suggestions. The subscriber provides a *reward* in tokens if the user watches one of the recommended videos.

### Subscribing to Other Agents
It may be adventageous for agents to build on recommendations from other agents. For example, one agent may classify a video according to some set of categories, another agent may classify a user according to some set of categories, and a third agent may use those two categorizations to match users to videos. 

## Application: Recommending Ads
As a more complex example, imagine a content provider has subscriptions to several ad producers. The content provider allows users to stream videos and occasionally inserts ads from the ad providers. Each ad producer gives the content provider some reward when one of their viewers clicks on their ad. The content provider sends queries to an agent to recommend which ads to play when different users watch different videos. 

In this case, an agent receives a query from the content provider that contains the following information:

- The user
- The video the user is watching
- Rewards in the form of cuts from the ad revenue for the user watching each ad

The agent must recommend the ad that maximizes their cut of the ad revenue given its best estimates for which ads the user would click on the first place. 

### Recommending Times for Ad Interruptions
A more complex variant could involve recommending the best time to interrupt the video with the ad. Participating agents would have to experiment on videos to determine which points can best be used as "cliff hangers" to place an ad. Alternativey, a content provider might query separate agents that just try to figure out the best time to place ads in different videos. They'd perhaps just be given the video and would return one or more times to insert ads associated with different conficence levels.

# Prediction API
Subscribers and agents need to be able to interact through a basic API that they can use to agree upon the format of the input data, the format of the recommendation data, and the format of the observation. Recommenders would publish their services on web3 homepages that document their contract's API. The API must include the following information:

- Format of the input data
- Format of observations

# Communication Via Smart contract
Since agent-environment systems are versatile and well studied, it should be sufficient to enforce communication between agents and subscribers through a common smart contract. Agents would register the format of their input and output data, and a smart contract address to call for predictions. Subscribers would call the contracts and provide rewards and observations. It would be entirely up to the agent whether or not to provide predictions, and up to the subscriber to provide a reward. This way bad agents can be ignored by subscribers and subscribers that always have a low probability of sending a reward (maybe they're just not paying) can be ignored by agents. 
