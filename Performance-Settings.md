This pages provides a brief overview of all VotingPlugin config options to can optimize plugin performance.

### Mysql
Adjust concurrent plugin connections to mysql database  
Having more than can improve performance slightly, but more than 2 is won't make much of a difference

    MaxConnections: 1

### TopVoter settings
Disabling loading unneeded top voter data can improve background performance.  
Especially when multiple servers with large amounts of users are present

    # These are required to be enabled in order for top voter awards to work
    LoadTopVoter:
      AllTime: true
      Monthly: true
      Weekly: false
      Daily: false

Lowering this number improves background loading performance with large amounts of users
      
    # Maxium number of players to show on top voter
    # Set to -1 for no limit
    MaxiumNumberOfTopVotersToLoad: 1000

### Background task settings
Enabling this allows persite cooldown rewards/reminders, but uses more resources

    # Enable per site cooldown events, requires more resources to use
    # Requires restart
    PerSiteCoolDownEvents: false

Enabling this disables cool down checks for all voting sites combined. Has no effect on vote reminders

    # If true, cooldown check is disabled
    DisableCoolDownCheck: false

Enabling this may improve performance slightly

    # If true, disable PlayerInteractEvent (for clicking signs and skulls)
    DisableInteractEvent: false