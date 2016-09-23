1. Install plugin (drag and drop to plugins folder)
2. Restart Server
3. Make sure votifier is properly setup, as in server gets votes - Good video tutorial can be found [here](https://www.youtube.com/watch?v=KlzjHYSb5nU)
4. Now setup VoteSites/Rewards:  
  1. [Create VoteSite files](https://github.com/Ben12345rocks/VotingPlugin/wiki/Adding-VoteSites):  
    * Vote on website, will cause file to be autocreated and disabled by default, make sure to open the file and enable it (Located at VotingPlugin/VoteSites/SITENAMEHERE.yml - SiteName will be the service site by default)
    * Create file manually, take a look at the VoteSiteExample.yml - File name is the site name (Without .yml)
    * Create ingame, /av gui (Middle click votesites)
  2. Setup [Reward files](https://github.com/Ben12345rocks/AdvancedCore/wiki/Reward-files):  
    * Create/Configure ingame, /acore gui (Middle click the reward icon)
    * Create file manually in AdvancedCore/Rewards/REWARDNAME.yml
    * List the reward file where you want it, just put the name of the file without the .yml (You can also add it ingame using /av gui on the vote sites)
5. Try voting and testing if all is working, use /av vote to do fake votes
5. By default, players will get the permission VotingPlugin.Player (which gives them the main player commands)
6. Configure other configs to your liking's
7. You should be all good to go! Contact me (Ben12345rocks) if you run into issues!
