### Wanna have players rewarded on multiple servers on one vote? Here's how! 

Have the plugin installed on the main spigot server that receives the votes from the voting sites. **The plugin does not get installed on bungee.**

In BungeeVoting.yml, add in your votifier information of the server you want to sent votes too. This supports multiple servers. Make sure to set Enabled to true. Here is an example:

    # BungeeVoting.yml
    Enabled: false

    Servers:
      Server1:
        # Votifier IP
        IP: ''
        # Votifier port
        Port: 8129
        # Votifier key of this server
        Key: 'PUBLICKEY'
        # Add custom service site, leave blank to use the service site from the vote
        ServiceSite: ''


### How it works:
####One main server receives the votes from the voting sites and forwards them to any other server defined in the config.

### You could also get any plugin that allows bungee voting as well, as long as it triggers the same votifier event on the server it will work

#### If you run into issues, leave them in the issues section (or on spigot page)