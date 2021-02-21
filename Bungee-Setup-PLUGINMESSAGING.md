## Bungee Setup PLUGINMESSAGING
- This setup is similar to SOCKETS, but requires a lot less work  
- Only caveat is it requires players to be online to send the votes to the servers  
- So if no players are online it will cache the votes to be processed later (Will store the time, so that won't be effected, shouldn't even notice anything happened)  
- Bungeecord also handles all totals/points addition rather than spigot servers, except for ingame commands  
- All servers point to the same MySQL table
- Requirements for setup below:  


### Bungee (VotingPlugin settings):
- BungeeMethod: PLUGINMESSAGING  
- SendVotesToAllServers: true (for a reward on each server) or false (reward on whatever server player connects to first)  
- Votifier setup on here only (no forwarding, nuvotifier forwarding method set to none)
- Set MySQL settings

### Spigot Servers:
- BungeeMethod: PLUGINMESSAGING  
- UseBungeecord: true  
- BungeeBroadcastAlways: false (If true, always broadcast, even on cached votes)  
- VoteSites setup on each server  
- Some clear cache settings may need to be set to true (Most will be enabled with UseBungeecord enabled)
- No votifier installed
- Set AllowUnJoined to true (Bungee has option and control over this)
- Set MySQL settings
- Restart may be required for it to work

Setup files example available [here](https://www.dropbox.com/s/upkw2xdxkea12fh/PLUGINMESSAGE-Example.zip?dl=0)



