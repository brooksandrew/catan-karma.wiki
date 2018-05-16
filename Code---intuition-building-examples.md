Simple example computing the pmf for a scenario where a player has a single settlement (or collection of settlements) that can produce 1 and only 1 resource per dice roll.  The resource payout probability is 1/3.

```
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