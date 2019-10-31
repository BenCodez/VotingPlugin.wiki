### VotingPlugin on each server + Bungee - IN BETA, NOT RECOMMENDED CURRENTLY:
- Have VotingPlugin on each server
- NuVotifer with VotingPlugin on Bungee server with mysql setup
- Setup votesites
- Rewards on each server or just one (Option in bungee config)
- Bungeecoord set to true on each server
- socket servers setup (in configs) and server names
- BungeeBroadcast to do a global broadcast

### Votifier forwarded to each server:
- Votifier forwarding to each server with VotingPlugin (Independent storage)

### VotingPlugin on each server with mysql, no vote forwarding, global reward (1 reward on neetwork):
- Votifier to one server with VotingPlugin (with ProcessRewards set to false, like a hub server)
- Rewards/votesites on each server setup
- Clear cache settings set to true
- AlwaysUpdate set to ture