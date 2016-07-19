In addition to the standard rewards for each site, you can also specify a reward for:
- First Vote
- Voted on all sites in 1 day
- [Cumulative Votes](https://github.com/Ben12345rocks/VotingPlugin/wiki/CumulativeReward) (With option per day and ability for per votesite)
- Vote Party - Give users a reward after a certain amount of votes (With option for all players or only ones that voted)

You can configure the following in Rewards.yml

Default Rewards.yml:

    # Other rewards other than vote sites rewards are set here 
    # To disable reward set value to []
    # Eg:
    # FirstVote: [] (All in one line)

    # First vote rewrrards
    FirstVote:
    - 'FirstVote'

    # All vote rewards
    # Reward for voting on all sites in one day
    AllSites:
    - 'AllSites'

    # Give rewards after certain number of votes
    VotesRequired: 0
    # Wether or not votes must be made in same day
    # Useful if you want to require a certain number of voting sites to be voted on
    # for a daily reward instead of all of them
    VotesInSameDay: false
    CumulativeRewards:
    - 'NumberOfVotes'

    VoteParty:
      # Wether or not vote party is enabled
      Enabled: true
      # Number of votes required to give rewards
      VotesRequired: 20
      # If true, players who did not vote to reach the votes required will 
      # recieve the reward
      GiveAllPlayers: false
      Rewards:
      - 'ExampleReward'