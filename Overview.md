## Helios: Decentralized Rewarding and Rating Model
![Table - HLO distribution](https://github.com/helios-h2020/h.extension-RewardingModel/blob/master/wiki-images/table_hlo_distribution.png?raw=true)

The main function of the decentralized reward system is to incentivize Helios users in the use of the platform. Users will be able to collect this incentive, in the form of a fungible token, and will be able to spend it for benefits within the platform (access to premium features, access to premium content, access to external services).

Why a decentralized (blockchain-based) reward system?
* An incentive system that is not dependent on a central issuer and has rules agreed by participants
* A censorship-free and transparent incentive system

The following figure shows the general scheme of the rewarding system:
* A user of the Helios network performs an action on the network that may be a candidate to be rewardable (according to system rules)
* The rewarding module manages the associated rules and incentives, confirms the rewardable action and applies the transfer of the corresponding tokens to the user's wallet
* The reward wallet accumulates such tokens as a balance of points that the user can use for other uses as if it were an internal currency of the system

![Diagram - general scheme](https://github.com/helios-h2020/h.extension-RewardingModel/blob/master/wiki-images/diagram1.png?raw=true)

As users contribute with valuable content or performing some of the identified rewardable actions on the network, they will earn Helios tokens rewards that will be directly linked to their relevance as a contributor on the Helios network. All rewards will initially transact via the Quorum Network through smart contracts.

A predetermined number of Helios tokens, based on the total daily activity directly linked with rewarding actions, will be issued at the end of each day as a Daily Reward Pool. An individual’s daily contribution will be determined by how much they contributed to the network that day relative to the entire community. This percentage will then be applied to the Daily Reward Pool to determine everyone’s daily token grants.

The following table outlines the scoring weight applied to each rewardable action to determine user contribution and relevance to the network:

![Table - Scores](https://github.com/helios-h2020/h.extension-RewardingModel/blob/master/wiki-images/table_scores.png?raw=true)

Hereafter, we present the main factors defined for the rewarding algorithms:

![Table - Algorithm factors](https://github.com/helios-h2020/h.extension-RewardingModel/blob/master/wiki-images/table_algorithm_factors.png?raw=true)

The total contribution of a user in the Helios network for a Reward Period (initially set to 1 day) is the following:

![Formula - Total contribution](https://github.com/helios-h2020/h.extension-RewardingModel/blob/master/wiki-images/formula1.png?raw=true)