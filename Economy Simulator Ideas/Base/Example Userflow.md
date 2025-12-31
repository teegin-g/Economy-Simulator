
# Example 1 - Price based settlement in a single industry

## Turn 0 / Initial State
User generates 10 consumers and 3 firms in a single market. There are 3 goods: Porsches, BMWs, and Volkswagens. At a given income tier, Porsches are prefered to BMWs, which are then prefer to Volkswagens. Consumer income follows a random normal distribution. 

Firms follow typical CES production and cost functions:

$$q = A(aL^\rho + (1 - a)K^\rho )^{1/\rho} $$
With elasticity of substitution: $$ \sigma = \frac{1}{1-\rho} $$
And a cost function $$C(w,r,q) = F + q(aw^{1-\sigma} + (1-a)r^{1-\sigma})^\frac{1}{1-\sigma}$$
