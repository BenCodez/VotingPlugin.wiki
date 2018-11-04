## 1 Vote per server:
Votifier on server to receive the vote from the site  
Method of forwarding the vote (NuVotifier, VoteForwarder)  
VotingPlugin on each server setup. Different databases on each.  

## 1 Vote per network:
Hub server with votifier to get the vote from the site.  
Each server with VotingPlugin on the same mysql database.  
Hub Server configs:

    ProcessRewards: false

Other servers:

    AlwaysUpdate: true
    ClearCacheOnUpdate: true
    ClearCacheOnJoin: true



