#### Give top voter awards to top voters. Configure timezone in Format.yml. Monthly rewards are given on month change (first day of new month). Weekly Top Voter Awards are given on week change (sunday). Daily top voter awards are given when its a new day.

#####Default TopVoterAwards.yml:

    # Top voter blacklist
    BlackList:
    - 'Notch'

    EnableMonthlyAwards: true
    # Rewards to give
    MonthlyAwards:
      # Position. 1 is first in top voter, 2 is second, etc...
      1:
        # Reward files to give
        Rewards:
        - 'TopVoter1'
      2:
        Rewards:
        - 'TopVoter2'
        
    EnableWeeklyAwards: false
    # Rewards to give on weekly top voter
    WeeklyAwards:
      # Position. 1 is first in top voter, 2 is second, etc...
      1:
        # Reward files to give
        Rewards:
        - 'WeeklyTopVoter1'
      2:
        Rewards:
        - 'WeeklyTopVoter2'
        
    EnableDailyRewards: false
    # Rewards to give on daily top voter
    DailyAwards:
      # Position. 1 is first in top voter, 2 is second, etc...
      1:
        # Reward files to give
        Rewards:
        - 'DailyTopVoter1'
      2:
        Rewards:
        - 'DailyTopVoter2'
        