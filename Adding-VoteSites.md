![](http://i.imgur.com/m4b5bQA.png)

See the default [here](https://github.com/Ben12345rocks/VotingPlugin/blob/master/VotingPlugin/VoteSites/ExampleVoteSite.yml)

Create VoteSite files:  
  * Vote on website, will cause file to be autocreated and disabled by default, make sure to open the file and enable it (Located at VotingPlugin/VoteSites/SITENAMEHERE.yml - SiteName will be the service site by default)
  * Create file manually, take a look at the VoteSiteExample.yml - File name is the site name (Without .yml)
  * Create ingame, /av gui (Middle click votesites)

Configuration:
* List what reward files you want to give as a reward (Define rewards in the reward files)
* Enabled the votesite and your all good to go
* VoteDelay is how often you can vote, this won't prevent votes but is used for stuff like /vnext
* VoteURL - URL in /vote or GUI's
 
Example vote site:

    ServiceSite: 'PlanetMinecraft.com'
    VoteURL: 'link to vote URL here, used in /vote'
    VoteDelay: 24
    Rewards:
    - 'ExampleReward'
   


