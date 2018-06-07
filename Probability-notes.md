#### Poisson Binomial

The [Poisson Binomial] distribution is close to representing resource generation... but not quite.  It doesn't handle the cases of cities or multiple settlements when the number of successes (parameter k) that can truly occur are not consecutive numbers starting from 0.  For example there is a 0 probability that a player will get 1 resource if they only have cities.  They will receive either 2 or 0 resources.  This is because the [support](https://www.quora.com/What-is-support-of-a-probability) of the distribution is is jumpy ([1,2,4,5,7] rather than [1,2,3,4,5,6,7]). 

#### Hyper Geometric Distribution

https://en.wikipedia.org/wiki/Hypergeometric_distribution 

#### Exact CDF

https://www.wavemetrics.com/products/igorpro/dataanalysis/statistics/cdfs.htm

http://www.stat.cmu.edu/~larry/=stat705/Lecture12.pdf

#### Generating Functions 

See last comment: https://stats.stackexchange.com/questions/177199/success-of-bernoulli-trials-with-different-probabilities

#### Empirical CDF

Deriving an approximate CDF from observed data.  Not directly relevant.
https://www.mathworks.com/help/stats/examples/nonparametric-estimates-of-cumulative-distribution-functions-and-their-inverses.html

[Poisson Binomial]: https://en.wikipedia.org/wiki/Poisson_binomial_distribution