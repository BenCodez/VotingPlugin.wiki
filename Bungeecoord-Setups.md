## VotingPlugin on each spigot server + Bungee (No votifier forwarding, most complicated, but most advanced):
###  Important information:
  - Ports available for sockets and ability for servers to communicate with each other
  - Same encryption file on all servers (VotingPlugin/secretkey.key) 
  - Socket servers setup (in configs), bungee and spigot servers with the other server information on each server (Similar to votifier forwarding)
  - Test with /votingpluginbungee vote (player) (site) - If this doesn't work then it is not setup correctly
  - Global broadcasts: enable in bungee and/or spigot servers configs

###  On Bungee:
  - NuVotifier
  - VotingPlugin:
    - MySQL same as other servers
    - Socket servers setup (Bungee server and relevant spigot servers)
    - Option to give reward on each server or all of them
    
  
###  On each spigot server:
  - No votifier
  - VotingPlugin:
    - MySQL same as other servers
    - usebungeecord: true
    - Socket server setup (Add info to bungee and vise versa)
    - Setup votesites on each server (Needs to be the same names)

## Votifier forwarded to each server (Easiest):
- Votifier forwarding to each server with VotingPlugin (Independent storage required)


## VotingPlugin on each server with mysql, no vote forwarding, global reward (1 reward on neetwork, semi easy):
- Votifier to one server with VotingPlugin which receives the vote (with ProcessRewards set to false, like a hub server)
- Rewards/votesites on each server setup
- Clear cache settings set to true
- AlwaysUpdate set to ture