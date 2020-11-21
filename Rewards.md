### For everything that reward files can do can be seen [here](https://github.com/BenCodez/AdvancedCore/wiki/Reward-files).

You can only do any of the following for any rewards defined within the plugin, reward files are not mandatory:

### Rewards are defined usually under the Rewards Section (Some areas it is different, i.e. FirstVote, EverySiteReward, etc):

    Rewards:

### Directly define rewards (Recommended, no reward files required):

    Rewards:
      Money: 100
      Commands:
      - 'say %player%'
      # Anything that reward files can do can be done here
      # This auto converts into a reward file automatically
      # Items, etc
      # See ExampleBasic or ExamapleAdvanced in VotingPlugin/Rewards for all possible configurations
      # Be sure to follow proper spacing

### Or just list commands, like so (Recommend using above method):
#### / is required for it to execute commands in this case only

    Rewards:
    - /say %player%

### Or you can either list rewards files (Files located in plugins/VotingPlugin/Rewards), like so:

    Rewards:
    - 'RewardFile1'
    - 'RewardFile2'

### Or have a reward file, like so:
  
    Rewards: 'RewardFile1'

## 

### Placeholders (Use within reward file):
    
    %player% = Player name
    %date% = Date of execution
    %money% = Money player got (With random number support)
    %exp% = Exp player got (With random number support)

## Two different examples of doing the same reward

### Directly defined:    

    Rewards:
      Commands:
      - 'command here'

### Using reward files

    Rewards:
    - command

#### VotingPlugin/Rewards/command.yml:

      Commands:
      - 'command here'
