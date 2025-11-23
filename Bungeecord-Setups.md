## New updated wiki available here https://wiki.bencodez.com/en/VotingPlugin/Proxy-Setups

## Running on bungeecord:
### [BungeeMethod PLUGINMESSAGING](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-PLUGINMESSAGING)  
- This is the best and easiest method currently
- Proxy server has votifier only
- Global/per server reward
- Pretty easy to setup
- Almost drop and go, minor setup (Click above for details)

### [BungeeMethod REDIS](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-REDIS)
- Similar to PLUGINMESSAGING
- Minor configuration
- Global/per server rewards
- Proxy server has votifier only

### [BungeeMethod MQTT](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-MQTT)
- Similar to PLUGINMESSAGING
- Minor configuration
- Global/per server rewards
- Proxy server has votifier only

### [BungeeMethod SOCKETS](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-SOCKETS)  
- Hardest method (Would try PLUGINMESSAGING first)
- Global/per server reward
- No votifier forwarding required
- Last resort method generally

### [BungeeMethod MYSQL](https://github.com/BenCodez/VotingPlugin/wiki/Bungee-Setup-MYSQL)
- NOT RECOMMENDED AT THIS TIME
- Changed in recent dev builds, but use other methods if possible first

### [Multi-Proxy](https://github.com/BenCodez/VotingPlugin/wiki/Multi-Proxy-Setup)
- Use PLUGINMESSAGING or REDIS with multiple proxies
- Experimental but working

## Without running on bungee:
### Votifier forwarding to each server (independent storage)
- Each server runs independently from each other, as a standalone server
- Uses votifier forwarding method

## Running on velocity:
Velocity requires a mysql driver to be installed, one available [here](http://bencodez.com/job/MySQLDriver/) (install as a plugin in plugin folder) will allow VotingPlugin to run on velocity with no compatibility layer. Works the exact same as bungeecord.

