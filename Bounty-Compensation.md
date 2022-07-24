# USDC

The bounty pricing chart is as follows:

|     | A             | B     | C            | D             | E              | F              | G              |
| --- | ------------- | ----- | ------------ | ------------- | -------------- | -------------- | -------------- |
| 1   | Profit        | Boost | Time: <1 Day | Time: <1 Week | Time: <2 Weeks | Time: <1 Month | Time: 1 Month+ |
| 2   | Profit: <10%  | 10%   | $100         | $200          | $300           | $400           | $500           |
| 3   | Profit: <50%  | 50%   | $500         | $1,000        | $1,500         | $2,000         | $2,500         |
| 4   | Profit: <100% | 100%  | $1,000       | $2,000        | $3,000         | $4,000         | $5,000         |
| 5   | Profit: 100%+ | 200%  | $2,000       | $4,000        | $6,000         | $8,000         | $10,000        |

Original post https://github.com/ubiquity/ubiquity-dollar-development/discussions/184#discussioncomment-2946364

# Ubiquity (UBQ Token)

This is an additional incentive to get the bounties done promptly. If a bounty is completed within the defined "Time" associated with the bounty, a 1:1 USDC:UBQ bonus will be added to the bounty hunter's compensation. As the bounty hunter is late , then we taper off the UBQ reward (but still pay 100% of the cash compensation). The formula can be calculated linearly, by the day. For example, for a bounty labeled as "<1 Week" we expect a max of 7 days for it to be completed.

- Scenario A: Bounty hunter takes 2 weeks; Gets 1000 USDC + 0 UBQ.
- B: Bounty hunter takes 1 week; Gets 1000 USDC + 1000 UBQ.
- C: Bounty hunter takes 10 days; Gets 1000 USDC + 571 UBQ.

```
7 days / 10 days = 1.4285714286 (the hunter used 143% of the allotted time, aka they are late)
2.0 - 1.4285714286 = 0.5714285714 (57% remaining until 200% time, aka 0 UBQ rewards)
0.5714285714 * 1000 UBQ = 571.4285714 UBQ (57% of the originally promised UBQ rewards, because they are late)
```

