## Running on bungeecord:
### [BungeeMethod SOCKETS](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-SOCKETS)  
- Hardest method (Would try another method first)
- Global/per server reward
- No votifier forwarding required

### [BungeeMethod PLUGINMESSAGING](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-PLUGINMESSAGING)  
- This is best method apart from MYSQL currently
- Bungee server has votifier
- Global/per server reward
- Pretty easy to setup
- Almost drop and go, minor setup
- No votifier forwarding required

### [BungeeMethod MYSQL](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-MYSQL)
- Running on bungeecoord not required, but recommended to avoid reward delay
- Uses MYSQL to transfer votes between servers (With votingplugin on bungee telling other servers to check for votes)
- Can also broadcast cross server
- Only 1 reward per network only
- Pretty easy to setup
- Votifier going to one spigot server only

## Without running on bungee:
### Votifier forwarding to each server (independent storage)
- Each server runs independently from each other, as a standalone server

