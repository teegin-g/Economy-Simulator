# Description
I want to create a toy economy simulator based on microeconomic theory, with the goal of simulating a multi-product market economy. 

It would consist of consumers and producers and take course over a series of turns. Each turn, producers supply goods to the market, and consumers purchase goods according to their preferences and budget. At the end of the turn, if there is excess demand, producers raise prices. If there is excess supply, prices fall, if they are equal then they stay the same. 
# Turns
The economy/markets progress via 'turns' that process transactions and events given the set state of the market. This represents a time dimension of the simulator and allows for modeling different initial states or introducing exogenous shocks.
Turns are resolved as follows:
1. Consumers purchase goods according to utility function (preference + budget constraints)
2. Transactions are recorded and inventory is deducted from market
3. Producers adjust prices (higher/lower) based on excess demand/supply

# Entities / Agents
## Consumers
In accordance with economic theory, each market, and in turn the economy, consists of consumers who purchase goods. For given sets of goods/products, consumers are given internal preferences that dictate how much of each good they purchase given the price of the good and their budget constraints.

### Preferences and utility functions
Consumer preferences are represented by customizable utility functions that encapsulate
- Diminishing marginal utility
- Income effects/quality preferences — within a category of goods, consumers should purchase the higher quality good as income increases
Each turn, based on preferences and income, consumers purchase goods from the market at their given price such that it maximizes their utility function.

#### Utility Functions and Optionality
Ideally, consumer utility functions for preferences can vary across consumers (utility function for all consumers in a market can be changed) or within consumers (varying utility functions amongst consumers in a market). In other words, the ability to globally or specifically change utility function parameters

Further, the type of model using for these utility functions should also be changeable, like picking between linear or cobb douglas functions. 
## Firms
Firms represent suppliers in the simulation, with each firm object representing a singular supplier. Firms are grouped into markets/industries based on the type of good they produce. Each turn, a firm produces a set amount of goods or sets a particular price for a good depending on whether they're a price taker or setter.

### Cost and Production Functions
Each firm has a cost and production function. The production function describes how much production of good (output) varies with inputs (labor and capital). The cost function describes how much cost varies with marginal cost of production and fixed costs.
#### Optionality
Like utility functions, the production and cost functions should have many selectable varieties (linear/polynomial/exponential/log forms) and allow parameters to be modified for individual firms and market/economy wide. 

### Industry variability in production/cost functions
Industries (groups of firms producing the same firm) should have their own (optional) production and cost functions to represent unique structures. For example, an 'oil industry' would consist of firms with very high fixed costs and low variable costs, while a 'software' industry would have high variable costs but low fixed costs.

## Entry and Exit
Depending on current market conditions, firms have the ability to exit or enter a market at the end of each turn.

# Market Settling 
Markets are 'settled' at the end of each turn. Settlement basically finalizes transactions between consumers/producers depending on a price settling model/mechanism that the user specifies. After settlement, the next turn begins.


#  Market Settling Mechanisms
## Settlement Determination
Depending on mechanism and 

## Settlement Mechanisms.
In accordance with economic theory, product/goods markets should be able to settle by varying mechanisms or functions.

### Price based settlement
If a price based settlement mechanism is selected, then Firms produce goods based on their production function and cost constraint. Consumers purchase goods based on their utility functions based on the current price and budget constraint. 

For example, the simple price based ODE
$$ P_{t+1} = P_{t} + \lambda(D_{t} - S_{t}) $$

### Quantity based settlement


### Auctioneer (Walrasian) settlement
