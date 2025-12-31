
# Model Optionality
Since the simulator is based on economic theory, core systems like price settlement, production and consumption decisions, etc, should be swappable. 

For example, given a current state of the economy (config params), let me see how the subsequent state is determined under different pricing systems (does the market fluctuate based on an Evans price adjustment model, price over time as a function of quantity demanded vs supplied, or a marshallian model where quantity demanded and supplied is a function of price). 

The choice of models will fleshed out throughout development, in order of increasing complexity.