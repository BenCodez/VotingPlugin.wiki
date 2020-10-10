### 1. Install plugin (drag and drop to plugins folder) and restart
### 2. Make sure votifier is properly setup, as in server gets votes - Good video tutorial can be found [here](https://www.youtube.com/watch?v=KlzjHYSb5nU)
### 3. [Create/Setup VoteSites](https://github.com/Ben12345rocks/VotingPlugin/wiki/Adding-VoteSites) (Multiple methods):  
  * (Easiest) Vote on website, will cause a site to be auto-generated (enabled by default) with the correct service site
     * votifier must be setup properly for this to work
  * (Medium) Create ingame, /av gui (Middle click votesites and enter name, then enter values)
  * (Hardest) Add manually to VoteSites.yml (See the examples in the file)

   Note: The service site must be correct, else there will be no rewards given. Service site will be said in console on every vote
### 4. Setup [Rewards](https://github.com/Ben12345rocks/AdvancedCore/wiki/Rewards)  
#### Anything in the example rewards files can be put under Rewards anywhere in the plugin where applicable
### 5. Try voting and testing if all is working, use "/av vote (player) (site)" to do fake votes
### 5. Setup Permissions (By default, players will get the permission VotingPlugin.Player, which gives them the main player commands)
#### Note: permissions separated by |, use /av perms ingame, even allows checking what a player can access
### 6. You should be all good to go! Contact me (BenCodez) if you run into issues