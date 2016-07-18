![](http://i.imgur.com/m4b5bQA.png)

See the default [here](https://github.com/Ben12345rocks/VotingPlugin/blob/master/VotingPlugin/VoteSites/ExampleVoteSite.yml)

**Note: This is for version 4.0+, so just copying and pasting won't work for older versions, as it is different!**

Adding a VoteSite:
* Configure votifier if not done so (very important)
* Cast a vote and in console (or log) you will see it will say unregistered site - if not registered in config (and received a vote from "SiteHere") - This is the ServiceSite that must be added in the config of the vote site file, else votes won't work properly. 
* If enabled, the plugin can automaticly generate the votesite on vote, and automaticly put in the service site i there (Recommended)
* If not enabled in Config.yml, do /av VoteSite (Sitename) create - This will generate the file with default values. Then set the service site with /av VoteSite (SiteName) SetServiceSite (ServiceSite). Configure the rest to your liking

* List what reward files you want to give as a reward (Define rewards in the reward files)
* Enabled the votesite and your all good to go
 
Example vote site:

    ServiceSite: 'PlanetMinecraft.com'
    VoteURL: 'link to vote URL here, used in /vote'
    VoteDelay: 24
    Rewards:
    - 'ExampleReward'
   


