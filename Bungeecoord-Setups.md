### VotingPlugin on each server + Bungee - IN BETA, NOT RECOMMENDED CURRENTLY:
- Have VotingPlugin on each spigot server (with usebungeecord:true and server name setup, config.yml)
- NuVotifer with VotingPlugin on Bungee server with mysql setup
- Setup votesites on each server
- Rewards on each server or just one (Option in bungee config)
- Socket servers setup (in configs), bungee and spigot servers
- Global broadcasts: enable in bungee and spigot servers

### Votifier forwarded to each server:
- Votifier forwarding to each server with VotingPlugin (Independent storage)

### VotingPlugin on each server with mysql, no vote forwarding, global reward (1 reward on neetwork):
- Votifier to one server with VotingPlugin (with ProcessRewards set to false, like a hub server)
- Rewards/votesites on each server setup
- Clear cache settings set to true
- AlwaysUpdate set to ture