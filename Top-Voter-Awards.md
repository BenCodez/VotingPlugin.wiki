#### Give top voter awards to top voters. These are given automaticly on month change in current time zone. When they are a given a file will be created listing the top voters (in TopVoters folder in plugin folder)

#####Basic Example:

    Awards:
      # Position - Must be a number, can go as far as you want
      1:
        # Rewards are similar to vote sites
        Money: 5000
        Items:
          Diamond:
            ID: 264
            Data: 0
            Amount: 5
            Name: '&cTop voter gift, First Place'
        Commands:
          Console:
          - 'say %player% is first!'
      2:
        Money: 3000
        Items:
          ID: 264
          Data: 0
          Amount: 5
          Name: '&cTop voter gift, Second Place'