### Wanna have players rewarded on multiple servers on one vote? Here's how!  

### This is for the basic version of BungeeVoting (which means servers must be on same host), advanced version is for advanced users only.

#### NOTE: Version 3.3+ adds support for servers on different hosts, older versions will require servers to be on the same host.

##### 1. Make sure this plugin is installed on all the servers you want players to recieve votes on
##### 2. Make sure votifier is linked to one of these servers
##### 3. Now in the BungeeVoting.yml of the server that is linked to votifier, set SendBungeeVotes to true (SendBungeeVotes: true)
##### 4. On all the other servers have RecieveBuneeVotes set to true (RecieveBungeeVotes: true), and copy settings like VoteSites, BonusRewards over to other servers as well
##### 5. Now finally make sure RecievePort is the same as one of the send ports on your main server with send votes on and make sure your SendPorts (atleast one of them) are the same as your RecievePort on the other servers (1335 by default, change this if you run into port already taken issues, etc)
##### 6. Restart servers (not just /av reload)
##### 7. Vote and watch players get rewarded on multiple servers! 


#### You could also get any plugin that allows bungee voting as well, as long as it triggers the same votifier event on the server it will work

#### If you run into issues, leave them in the issues section (or on spigot page)