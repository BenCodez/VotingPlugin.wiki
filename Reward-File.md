![](http://i.imgur.com/hKOAj4Z.png)

Reward files is how player gets reward. They can be given on voting, or via Rewards.yml (First vote, all sites, Number of votes)

Requirements to give reward possiblities:
- Permission
- World
- Chance

Possible Rewards/Effects that can be defined:
- [Items](https://gist.github.com/Ben12345rocks/340a07f151def3b87f95b60d198000b7) (with random item amounts possible)
- [Money](https://gist.github.com/Ben12345rocks/15fd01020f4ac0a7982c1ce6e64789bc) (with random money amounts possible)
- [Commands](https://gist.github.com/Ben12345rocks/af93883b90f24f04cea51b675701d551)
- Potion Effects
- Title
- BossBar
- ActionBar
- Sound
- Particle Effect
- Custom Message (or default message in Format.yml)

Advanced:
- Randomly pick a reward file to give on chance, Also option if chance is unlucky give fallback reward
- Delay when to run reward file (useful for giving players perk on vote, then removing x hours later)
- Run reward file at specific time

See [ExampleReward](https://github.com/Ben12345rocks/VotingPlugin/blob/master/VotingPlugin/Rewards/ExampleReward.yml) for examples on the above! 