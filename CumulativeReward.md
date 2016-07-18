CumulativeReward is an award which will be given on certain number of votes. They can be per votesite or in total. 

VoteSite Example (Placed in votesite file):

    #the player will get that reward for every 20 times he votes on that site. Can use the standard rewards. No Commands to set these currently.
    CumulativeReward:
      Votes: 20
      Rewards:
      - 'cumulative'

Total Example (In Rewards.yml):

    # Give rewards after certain number of votes
    VotesRequired: 0
    # Wether or not votes must be made in same day
    # Useful if you want to require a certain number of voting sites to be voted on
    # for a daily reward instead of all of them
    VotesInSameDay: false
    CumulativeRewards:
    - 'NumberOfVotes'
