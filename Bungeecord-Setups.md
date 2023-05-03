## Running on bungeecord:
### [BungeeMethod SOCKETS](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-SOCKETS)  
- Hardest method (Would try PLUGINMESSAGING first)
- Global/per server reward
- No votifier forwarding required
- Last resort method generally

### [BungeeMethod PLUGINMESSAGING](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-PLUGINMESSAGING)  
- This is best method currently
- Bungee server has votifier
- Global/per server reward
- Pretty easy to setup
- Almost drop and go, minor setup (Click above for details)
- No votifier forwarding required

### [BungeeMethod MYSQL](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-MYSQL)
- Running on bungeecoord not required, but recommended to avoid reward delays (2-3 minutes at most)
- Uses MYSQL database to transfer votes between servers (With votingplugin on bungee telling other servers to check for votes, rather than waiting for background task)
- Can also broadcast cross server
- Only 1 reward per network only
- Pretty easy to setup
- Votifier going to one spigot server only

### [Redis](https://github.com/BenCodez/VotingPlugin/wiki/Redis-Setup)
- Use PLUGINMESSAGING with redis servers
- Experimental

## Without running on bungee:
### Votifier forwarding to each server (independent storage)
- Each server runs independently from each other, as a standalone server
- Uses votifier forwarding method

## Running on velocity:
As of this writing using the latest release (6.4 or above) and a mysql driver installed, one available [here](http://bencodez.com/job/MySQLDriver/) (install as a plugin in plugin folder) will allow VotingPlugin to run on velocity with no compatibility layer. Works the exact same as bungeecord.

