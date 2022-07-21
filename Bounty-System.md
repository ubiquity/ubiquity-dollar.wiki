# Welcome to the crypto metaverse
Where capitalism runs rampant and cash is king...

![giphy](https://user-images.githubusercontent.com/4975670/179467773-76788f29-1050-4bf4-a44e-82add006f581.gif)

Currently, we are prototyping our bounty system with a sole focus on our product needs. The group chat for our developer bounties is here https://t.me/+tQyUKVfv3nNlYTU5

## Hiring process
The team appreciates:
- High technical skills.
- Real enthusiasm and idea generation in the areas of Ubiquity.
- Clear and interesting communication in meetings.
- Other team members might add what they appreciate.

At the moment, we are considering such stages of hiring:
1. Responses to forms + can be an interview 
2. Participation in brainstorming sessions + solving paid bounties 
3. Part-time or project involvement 
4. Full-time is possible in a while, but not guaranteed to be offered


## Rules

0. Go to our issues page and see which are assigned to Ubiquity Bounties https://github.com/ubiquity/ubiquity-dollar-development/issues/assigned/ubiquity-bounties
1. Request to handle a bounty by posting on its GitHub issue. Once approved by a Bounty Master, you are authorized to begin. When a bounty is approved, the Bounty Master writes a comment in a GitHub issue that it's assigned to a specific developer. This is so we don't have multiple bounty hunters working on the same issue. 
2. Fork the repository, open up a pull request, and associate it with the issue of the bounty. Frequently commit to your pull request to keep the organization up-to-date on your progress, and to ensure that all builds/tests pass.
3. Keep detailed questions in the discussion under the issue. For higher frequency communications needs, please use the Telegram group to communicate with the Bounty Masters. 
4. Complete the bounty within the allotted time (it is expected that your first bounty will take extra time because you may need to become familiar with the codebase)
5. Notify the Bounty Master when the final commit has been made. Our CI/CD makes the review process fast!
6. The Bounty Master will close the issue if your solution is satisfactory. 
7. Post your USDC/UBQ Ethereum wallet address in the issue to receive your USDC + UBQ bounty!

### Approach to dependencies 
- Use exactly the same versions of dependencies that are specified in the repository
- TBD

### Approach to PR 
- Create PR for each bounty separately
- Keep in mind that PR reviews take place at least 2 times a week
- TBD

## Definitions

### Bounty Master

A core Ubiquity team member with the authority to set and distribute bounties.
As of date the current bounty masters are 
- [pavlovcik](https://github.com/pavlovcik) 
- [sergfeldman](https://github.com/sergfeldman)

### Bounty Hunter

A member from the community seeking to complete the bounties.

### Time
The amount of time estimated by the bounty master required to finish the task.

### Profit
Increases profitability ("business impact")
So assuming we define the cost associated with the current state of maintenance of a product (e.g. burn rate $1000 a month allocated to current state of product) then we can define changing profit relative to the existing state of the burn.

Small: unlikely to change profits (0-10%) - e.g. burn rate is now $900
Medium: moderate savings (10-50%) - e.g. burn rate is now $500
Large: big savings (50-100%) - e.g. burn rate is now $0
And from an external perspective: the profit percentage can still increase according to the scale above if revenue is increased from an improvement/new feature.

Original post https://github.com/ubiquity/ubiquity-dollar-development/discussions/184#discussion-4117253

## Compensation

### Cash (USDC)

The pricing model is as follows: 

|   |       A       |  B  |      C       |       D       |       E        |       F        |       G        |
|---|---------------|-----|--------------|---------------|----------------|----------------|----------------|
| 1 | Profit          | Boost   | Time: <1 Day | Time: <1 Week | Time: <2 Weeks | Time: <1 Month | Time: 1 Month+ |
| 2 | Profit: <10%  | 10% | $100         | $200          | $300           | $400           | $500           |
| 3 | Profit: <50%  | 50% | $500         | $1,000        | $1,500         | $2,000         | $2,500         |
| 4 | Profit: <100% | 100%   | $1,000       | $2,000        | $3,000         | $4,000         | $5,000         |
| 5 | Profit: 100%+ | 200%   | $2,000       | $4,000        | $6,000         | $8,000         | $10,000        |

Original post https://github.com/ubiquity/ubiquity-dollar-development/discussions/184#discussioncomment-2946364

### Governance (UBQ Token)

This is an additional incentive to get the bounties done promptly. If a bounty is completed within the defined "Time" associated with the bounty, a 1:1 USDC:UBQ bonus will be added to the bounty hunter's compensation. As the bounty hunter is late , then we taper off the UBQ reward (but still pay 100% of the cash compensation). The formula can be calculated linearly, by the day. For example, for a bounty labeled as "<1 Week" we expect a max of 7 days for it to be completed.

Scenario A:

Bounty hunter takes 2 weeks; Gets 1000 USDC + 0 UBQ.

B: 

Bounty hunter takes 1 week; Gets 1000 USDC + 1000 UBQ.

C: 

Bounty hunter takes 10 days; Gets 1000 USDC + 571 UBQ.

```
7 days / 10 days = 1.4285714286 (the hunter used 143% of the allotted time, aka they are late)
2.0 - 1.4285714286 = 0.5714285714 (57% remaining until 200% time, aka 0 UBQ rewards)
0.5714285714 * 1000 UBQ = 571.4285714 UBQ (57% of the originally promised UBQ rewards, because they are late)
```

_See you space cowboy..._