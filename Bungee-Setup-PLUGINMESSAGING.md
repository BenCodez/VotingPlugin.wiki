## Bungee Setup PLUGINMESSAGING
### Note: This requires the latest dev build, use with caution, not fully tested yet
- This setup is similar to SOCKETS, but requires less work  
- Only caveat is it requires players to send the votes to the servers  
- So if no players are online it will cache the votes to be processed later (Will store the time, so that won't be effected)  
- Bungeecord also handles all totals/points addition rather than spigot servers  
- Requirements for setup below:  


### Bungee:
- BungeeMethod: PLUGINMESSAGING  
- SendVotesToAllServers: true (for a reward on each server) or false (reward on whatever server player connects to first)  
- Votifier setup on here only (no forwarding)

### Spigot Servers:
- BungeeMethod: PLUGINMESSAGING  
- UseBungeecoord: true  
- BungeeBroadcastAlways: false (If true, always broadcast, even on cached votes)  
- VoteSites setup on each server  




