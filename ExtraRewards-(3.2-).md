ExtraRewards are more of an advanced reward section, having the ability to do rewards based on chance and/or permissions. Default example in Example.yml below:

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
