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

### [Rewards](https://github.com/Ben12345rocks/VotingPlugin/wiki/Rewards)


*** All Together, using rewards example from above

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


*** Basic Example: No Commands, No lore/name on items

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
