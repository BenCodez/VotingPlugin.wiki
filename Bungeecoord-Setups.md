## Running on bungeecord:
[BungeeMethod SOCKETS](https://github.com/Ben12345rocks/VotingPlugin/wiki/Bungee-Setup-SOCKETS)  
- Currently the recommended method  

[BungeeMethod PLUGINMESSAGING](https://github.com/Ben12345rocks/VotingPlugin/wiki/Bungee-Setup-PLUGINMESSAGING)  
- Requires latest dev build, not fully tested

### VotingPlugin on each server with mysql, no vote forwarding, global reward (1 reward on neetwork, semi easy):
- Votifier to one server with VotingPlugin which receives the vote (with ProcessRewards set to false, like a hub server)
- Rewards/votesites on each server setup (Votesite names must match)
- Clear cache settings set to true (Recommend all of them)
- AlwaysUpdate set to ture
- Set BungeeMethod: MYSQL (using latest dev build and running on bungee) for more instant updates and global broadcasts (Not Required)

## Without running on bungee:
### Forwarding to each server (independent storage)
- Each server runs independently from each other

