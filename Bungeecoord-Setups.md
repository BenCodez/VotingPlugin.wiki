# VotingPlugin on each spigot server + Bungee (No votifier forwarding, most complicated, but most advanced):

## Running on bungeecord setups:
[BungeeMethod SOCKETS](https://github.com/Ben12345rocks/VotingPlugin/wiki/Bungee-Setup-SOCKETS)  
[BungeeMethod PLUGINMESSAGING](https://github.com/Ben12345rocks/VotingPlugin/wiki/Bungee-Setup-PLUGINMESSAGING)  

## Without running on bungee:
### Forwarding to each server (independent storage)
- Each server runs independently from each other

### VotingPlugin on each server with mysql, no vote forwarding, global reward (1 reward on neetwork, semi easy):
- Votifier to one server with VotingPlugin which receives the vote (with ProcessRewards set to false, like a hub server)
- Rewards/votesites on each server setup (Votesite names must match)
- Clear cache settings set to true (Recommend all of them)
- AlwaysUpdate set to ture