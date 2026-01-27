
See default config files for every setting, as this is very customizable. 

If you want one reward per vote across the entire network then disable SendVotesToAllServers


## Troubleshooting:
Testing communication:
- Check status & working condition with /votingpluginbungee status (Requires players to be online to test)
- See console for results

Test voting:
- Run bungee test vote with /votingpluginbungee vote (player) (site)

Double/Extra Rewards:
- Ensure server names in BungeeSettings.yml differ and match names in proxy server
- NuVotifier forwarding method set to none (And no votifier plugins on spigot servers)

Not working:
- Restart all servers
- Ensure required settings are working
- Test communication and run test votes (if that works check votiifer)


### Prevent Exploits (A bit overkill):
- These options are extra failsafes to prevent possible exploits
- These 2 settings must match on all servers
- Please ensure plugin messaging is working before enabling
- PluginMessageChannel:
  - Defaults to vp:vp
  - Channel used to send messages
- PluginMessageEncryption:
  - Defaults to false
  - When enabled secretkey.key must match on all servers (Generates when enabled)
  - Encrypts all messaging data and prevents someone trying to force votes

