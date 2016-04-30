ExtraRewards are more of an advanced reward section, having the ability to do rewards based on chance, permissions, and more. Can use the standard rewards as well. You can use commands to set these for the most part. Default example in Example.yml below:

    ExtraReward:
      Reward1:
        Chance: 40
        # for default example
        Permission: 'Reward1'
        Items:
          Diamond:
            ID: 264
            Data: 0
            Amount: 1
            MinAmount: 1
            MaxAmount: 4
            Name: '&aSpecial Prize'
        Money: 1000
        MinMoney: 100
        MaxMoney: 3000
        Commands:
          Console:
          - 'say %player% was lucky'

CumulativeReward is an award which will be given on certain number of votes per vote site. In the example below, the player will get that reward for every 20 times he votes on that site. Can use the standard rewards. No Commands to set these. Default Example.yml below:

    CumulativeReward:
      Votes: 20
      Money: 1000
      Items:
        Diamond:
          ID: 264
          Data: 0
          Amount: 1
          Name: '&4Cumulative Reward'      
