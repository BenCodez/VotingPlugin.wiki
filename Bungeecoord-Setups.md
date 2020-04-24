### VotingPlugin on each server + Bungee (No votifier forwarding of any kind, most complicated, but most advanced):
- Have VotingPlugin on each spigot server (with usebungeecord:true and server name setup, in config.yml) (Votifier not required)
- NuVotifer with VotingPlugin on Bungee server with mysql setup (All on the same database across servers)
- Setup votesites on each server (Need to be the same, except for the rewards)
- Rewards on each server or just one (Option in bungee config)
- Socket servers setup (in configs), bungee and spigot servers with the other server information on each server (Similar to votifier forwarding)
- Global broadcasts: enable in bungee and spigot servers configs
- Same encryption file on all servers (secretkey.key)
- Test with /votingpluginbungee vote (player) (site)

### Votifier forwarded to each server (Easiest):
- Votifier forwarding to each server with VotingPlugin (Independent storage required)

### VotingPlugin on each server with mysql, no vote forwarding, global reward (1 reward on neetwork, semi easy):
- Votifier to one server with VotingPlugin which receives the vote (with ProcessRewards set to false, like a hub server)
- Rewards/votesites on each server setup
- Clear cache settings set to true
- AlwaysUpdate set to ture