See the default [here](https://github.com/Ben12345rocks/VotingPlugin/blob/master/VotingPlugin/VoteSites.yml)

Adding a VoteSite:
* Configure votifier if not done so (very important)
* Cast a vote and in console (or log) you will see it will say unregistered site - if not registered in config (and received a vote from "SiteHere") - This is the Site that must be added, see below.

*** Now in VoteSites.yml add:

    VoteSites:
      # SiteName (Can be anything, just don't have 2 the same name)
      PMC:
        # The serviceName from the vote, has to be correct to work correctly
        Site: 'Site from above'
        # vote url for /vote, direct link to vote
        VoteURL: 'link to vote URL here, used in /vote'
        # Time between votes in hours (used for /vote next and reminder msg on login)
        votedelay: 24
Configuring Rewards:
Money:
* Can give money directly if vault is installed
* Another option is to use commands to give money

*** Money Example

    # Example gives $500 to player, set to 0 for none (Requires vault)
    VoteSites:
      PMC:
        Money: 500
Items:
* Can have a name, lore, enchants

*** Item Example

    # Voting sites - Example gives 1 diamond with name and lore specified
    VoteSites:
      # SiteName (Can be anything, just don't have 2 the same name)
      PMC:
        # items
        Items:
          # item (can be anything, just don't have 2 the same)
          Diamond:
            # Chance for item giving, out of 100
            # Set to 100 or 0 for always
            Chance: 40
            # item id
            id: 264
            # item data
            Data: 0
            # item amount
            Amount: 1
            # name - set to '' (that's 2 ') for no name, e.g Name: ''
            Name: '&4Example'
            # lore - set to '' (that's 2 ') for no lore, e.g Lore: ''
            Lore:
            - '&4Line 1'
            # Enchants - do not enter this below if you don't want enchants
            # Example gives Protection and Unbreaking 1
            # Enchants can be found here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
            Enchants:
              PROTECTION_ENVIRONMENTAL: 1
              DURABILITY: 1

Commands:
* Issue commands from console or as player

*** Command Example

    # Example runs console command 'say Example command: PLAYERNAME' and player command 'vote total'
    VoteSites:
      # SiteName (Can be anything, just don't have 2 the same name)
      PMC:
        # Commands to run on vote (when player is online)
        # use %player% for the player's name
        Commands:
          # Console commands
          Console:
          - 'say Example command: %player%'
          # Player commands
          Player:
          - 'vote total'

*** All Together, from above

    VoteSites:
      PMC:
        Site: 'PlanetMinecraft.com'
        VoteURL: 'link to vote URL here, used in /vote'
        votedelay: 24
        Money: 500
        Items:
          Diamond:
            id: 264
            Data: 0
            Amount: 1
            Name: '&4Example'
            Lore:
            - '&4Line 1'
            Enchants:
              PROTECTION_ENVIRONMENTAL: 1
              DURABILITY: 1[/SIZE]
        Commands:
          Console:
          - 'say Example command: %player%'
          Player:
          - 'vote total'


*** Basic Example

    VoteSites:  
      PMC:
        Site: 'PlanetMinecraft.com'
        VoteURL: 'link to vote URL here, used in /vote'
        votedelay: 24
        Money: 500
        Items:
          Diamond:
            id: 264
            Data: 0
            Amount: 1
