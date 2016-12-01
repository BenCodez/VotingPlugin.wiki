1. Install plugin (drag and drop to plugins folder)
2. Restart Server
3. Make sure votifier is properly setup, as in server gets votes - Good video tutorial can be found [here](https://www.youtube.com/watch?v=KlzjHYSb5nU)
4. Now setup VoteSites/Rewards:  
  1. [Create VoteSites](https://github.com/Ben12345rocks/VotingPlugin/wiki/Adding-VoteSites):  
    * Vote on website, will cause a site to be autocreated (if enabled in config, default is true)
    * Add manually to VoteSites.yml (See the example in there)
    * Create ingame, /av gui (Middle click votesites and enter name)
  2. Setup [Reward files](https://github.com/Ben12345rocks/AdvancedCore/wiki/Reward-files):  
    * Create/Configure ingame, /av gui (Middle click the reward icon to create new reward file)
    * Create file manually in AdvancedCore/Rewards/REWARDNAME.yml
    * List the reward file where you want it, just put the name of the file without the .yml (You can also add it ingame using /av gui on the vote sites)
5. Try voting and testing if all is working, use /av vote to do fake votes
5. By default, players will get the permission VotingPlugin.Player (which gives them the main player commands)
6. Configure other configs to your liking's
7. You should be all good to go! Contact me (Ben12345rocks) if you run into issues!