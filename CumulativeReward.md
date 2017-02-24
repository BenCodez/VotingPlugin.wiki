CumulativeReward is an award which will be given on certain number of votes. They can be per votesite or in total. 

VoteSite Example (Placed in votesite file):

    #the player will get that reward for every 20 times he votes on that site. Can use the standard rewards. No Commands to set these currently.
    Cumulative:
      # Number of votes required
      # Allows multiple cumulative rewards
      # Number be be around ' (E.g. '1')
      # Can have multiple listed here
      '20':
        Enabled: false
        # Wether or not votes must be made in same day/week
        # Useful if you want to require a certain number of voting sites to be voted on
        # for a daily/weekly reward instead of all of them
        VotesInSameDay: false
        VotesInSameWeek: false
        Rewards: []