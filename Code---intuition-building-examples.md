Simple example computing the pmf for a scenario where a player has a single settlement (or collection of settlements) that can produce 1 and only 1 resource per dice roll.  The resource payout probability is 1/3.

```python
# index represents number of resources... index 0 represents 0 resources.  value represents probability of pmf for X=x.
pmf = np.array([1, 0, 0, 0, 0])

# represents probability of collection resources for 1 settlement:  2/3 chance of 0, 1/3 of 1 resource.
p = np.array([2/3, 1/3, 0, 0, 0])

# create pmf for after 4 rolls (5 states, including starting position w 0 resources) 
for turn in range(5):
    print(turn, pmf)
    pmf = pmf*p[0] + np.roll(pmf, 1)*p[1]
```

```
0 [1 0 0 0 0]
1 [ 0.66666667  0.33333333  0.          0.          0.        ]
2 [ 0.44444444  0.44444444  0.11111111  0.          0.        ]
3 [ 0.2962963   0.44444444  0.22222222  0.03703704  0.        ]
4 [ 0.19753086  0.39506173  0.2962963   0.09876543  0.01234568]
```

Now let's assume a player upgrades a settlement to a city on turn 3.  Thus they can only receive 0 or 2 resources per turn after this point.  Note, we've lengthened the length of `pmf`, as each turn can now generate > 1 resource.  This could be set more smartly by calculating the max number of resources that can be collected at each turn.

```python
# index represents number of resources... index 0 represents 0 resources.  value represents probability of pmf for X=x.
pmf = np.array([1.0, 0, 0, 0, 0, 0, 0, 0])

# represents probability of collection resources for 1 settlement:  2/3 chance of 0, 1/3 of 1 resource.
p0 = np.array([2/3, 1/3, 0, 0, 0, 0, 0, 0])  # single settlement
p1 = np.array([2/3, 0, 1/3, 0, 0, 0, 0, 0])  # single city

# Now the player has upgraded the settlement to a city on turn 3.  So the payout vector is now a 2D array.
p = np.concatenate([np.tile(p0, (2, 1)), np.tile(p1, (3, 1))])

# create pmf for after 4 rolls (5 states, including starting position w 0 resources)
for turn in range(5):
    print(turn, pmf)
    pt = p[turn]  # payout vector of probabilities for roll `turn`
    pmf_t0 = pmf*pt[0]  # initializing the new pmf
    for k, kprob in enumerate(pt):  # iterate through the number of resources we can collect:
        if k == 0:
            continue  # we've already covered the 0 resource case with initialization of pmf_t0 above.
        pmf_t0 += np.roll(pmf, k)*kprob  # shift pmf for each payout opportunity
    pmf = pmf_t0  # update pmf
```

```
0 [ 1.  0.  0.  0.  0.  0.  0.  0.]
1 [ 0.66666667  0.33333333  0.          0.          0.          0.          0.  0.        ]
2 [ 0.44444444  0.44444444  0.11111111  0.          0.          0.          0.  0.        ]
3 [ 0.2962963   0.2962963   0.22222222  0.14814815  0.03703704  0.          0.  0.        ]
4 [ 0.19753086  0.19753086  0.24691358  0.19753086  0.09876543  0.04938272  0.01234568  0.        ]
```

The last block of code above can be equivalently expressed as:

```python
# create pmf for after 4 rolls (5 states, including starting position w 0 resources)
for turn in range(5):
    print(turn, pmf)
    pt = p[turn]  # payout vector of probabilities for roll `turn`
    for k, kprob in enumerate(pt):  # iterate through the number of resources we can collect:
        if k == 0:  # for scenario where zero resources are collected
            pmf_new = pmf*kprob  # initializing the new pmf
        else:  # we collect > 0 resources
            pmf_new += np.roll(pmf, k)*kprob  # shift pmf for each payout `k` opportunity
    pmf = pmf_new  # update pmf 
``` 