# This method has changed in 6.19+, not recommended on older versions

This setup requires VotingPlugin on proxy and every backend server you want rewards/voting info on. Votifier must only be on proxy. Requires mysql. See below for settings and troubleshooting steps.

## Bungee Setup MYSQL
- This is very similar to PLUGINMESSAGING, but uses MYSQL as the communication method
- VotingPlugin on every server you want rewards on (including proxy server)  
- Bungeecord also handles all totals/points addition rather than spigot servers, except for ingame commands (Option for this)  
- All servers point to the same MySQL table
- This will create a table called VotingPlugin_message_queue for sending messages
- Steps for Proxy/Spigot below:

### Bungee/Proxy (VotingPlugin settings, bungeeconfig.yml):
- Votifier setup on here only (no forwarding, nuvotifier forwarding method set to none)  
- BungeeMethod: MYSQL  
- SendVotesToAllServers: true (for a reward on each server) or false (reward on whatever server player connects to first)  
- Set MySQL settings, must match same table as the other servers (MySQL is required)  
- Set MaxConnections to atleast 5 for mysql

### Spigot/Backend Servers:
- No votifier installed (Votifier on bungee only) - votes will be ignored anyway (to prevent double votes)
- BungeeSettings.yml: 
  - BungeeMethod: MYSQL  
  - UseBungeecord: true  
  - Set the matching server name as setup on proxy server (REQUIRED or it won't work)  
- VoteSites: VoteSites setup on each server (only servicesites need to match)  
- Config.yml: 
  - Set AllowUnJoined to true (Bungee has option and control over this)
  - Set MySQL settings
  - Set MaxConnections to atleast 5 for mysql
- Restart may be required for it to work after setting everything

## Running on velocity:
Velocity requires a mysql driver to be installed, one available [here](http://bencodez.com/job/MySQLDriver/) (install as a plugin in plugin folder) will allow VotingPlugin to run on velocity with no compatibility layer. Works the exact same as bungeecord.

## Troubleshooting:
- Check status & working condition with /votingpluginbungee status (Requires players to be online to test)
- Run bungee test vote with /votingpluginbungee vote (player) (site)
- NuVotifier forwarding method set to none (And no votifier plugins on spigot servers)
- If still not working restart all servers and verify everything is set correctly
- Ensure VotingPlugin is on proxy server with nuvotifier on there as well
- VotingPlugin on all spigot servers you want rewards on
- If receiving double rewards at random check all servers names in bungeesettings.yml differ

## Old way (6.18.7 and below):


## This setup is the least popular and least efficient method. Use PLUGINMESSAGING instead.


VotingPlugin on each server with mysql, no vote forwarding, global reward (1 reward on network, semi easy):

### Bungeecoord (Optional to run on bungee, but recommended for faster vote rewards, otherwise it will be a big delay):
- Set BungeeMethod: MYSQL
- MySQL setup

### Spigot servers:
- One server receiving the vote from votifier (Hub server recommended, with ProcessRewards set to false)
- Each server with the same votesites (Rewards can differ)
- AlwaysUpdate set to true (May not be needed if running on bungeecoord
- MySQL setup

#### (Only if running plugin on bungee, BungeeSettings.yml)
- BungeeMethod set to MYSQL
- BungeeBroadcast: true (Send a broadcast to all servers)
- Enable UseBungeeCoord