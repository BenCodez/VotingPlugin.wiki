#### There is a placeholderapi expansion available to be downloaded on the expansion cloud of the plugin [PlaceHolderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/). List of placeholders below. These can be used in other plugins that have placeholderapi support.

## New WIP version for build 731 and above only, see below for current spigot builds
"No player" - Using a player placeholder without a player to reference  
".." - Using a placeholder that is not cached, should return a value once pulled again from cache (if enabled)  
"." or "..." - Using a placeholder that is not cached for the specific player, should almost never happen  

### Placeholder controls
- Add _process to end of placeholder to force a return value rather than . or .. if no cached value is ready, best option if you always need a value returned, do not use on main thread
- Add _nocache to end of placeholder to skip cache and retrive a live value, uses a direct mysql connection, do not use on main thread

### 
    # ---------------------------------------
    # Placeholderapi placeholders settings
    # ---------------------------------------

    # When enabled the command /vote setprimaryaccount (playername)
    # will be shown (after restart)
    # Primary account will be used instead of the players account to get
    # placeholder and other data such as vote reminding
    # Mainly to be used for alts and such
    UsePrimaryAccountForPlaceholders: false

    # Valid Options:
    # AUTO - Auto cache after they have been used (Recommended)
    # SPECIFIC - Only cache certain placeholders 
    # NONE - Don't cache any placeholders
    PlaceholderCacheLevel: AUTO

    # Placeholder controls
    # Add _process to end of placeholder to force a return value rather than . or .. if no cached value is ready
    # Add _nocache to end of placeholder to skip cache and retrive a live value, uses a direct mysql connection, do not use on main thread
    #

    # Set which placeholders to cache at all times
    # Use for placeholders to are pulled constantly or on the main thread
    # Mainly aimed for scoreboards that pull placeholders often
    # Placeholders may auto cache in certain conditions (if enabled above)
    # Will use additional memory, but not a lot
    # Still in early stages, please report bugs
    # Please remove VotingPlugin_ from the placeholder listed here
    CachedPlaceholders: []
    #- Total_AllTime

## Build 730 and below (6.11.3 and below)

#### Placeholder return codes:  
"No player" - Using a player placeholder without a player to reference  
".." - Using a placeholder on the main thread that isn't cached and AlwaysWaitForCache set to false  
"...." - Using a placeholder that isn't just cached yet and with AlwaysProcessPlaceholders set to false  

#### Default cache options:
Note: These are most performance efficient settings (without using cache), however placeholders can sometimes return values like the ones above instead of the intended value. If you get the other values as shown above set AlwaysWaitForCache and AlwaysProcessPlaceholders to true, that will always return a value. Just note it can crash the server if using with scoreboards.

        # ---------------------------------------
        # Placeholderapi placeholders settings
        # ---------------------------------------

        # When enabled the command /vote setprimaryaccount (playername)
        # will be shown (after restart)
        # Primary account will be used instead of the players account to get
        # placeholder and other data such as vote reminding
        # Mainly to be used for alts and such
        UsePrimaryAccountForPlaceholders: false

        # Always force placeholders to return value if the value isn't cached
        # This should prevent server from crashing when pulling placeholders on main thread
        # Only affects placeholderapi placeholders
        AlwaysWaitForCachePlaceholders: false

        # Always force placeholders to be processed and return a proper value
        # This has small chance of crashing the server (mainly with mysql and using placeholders on main thread)
        AlwaysProcessPlaceholders: false

        # Enable auto caching placeholders
        # Generally this works well, but if you need to cache placeholders manually set them below
        AutoCachePlaceholders: false

        # Set which placeholders to cache at all times
        # Use for placeholders to are pulled constantly or on the main thread
        # Mainly aimed for scoreboards
        # Placeholders may auto cache in certain conditions
        # Will use additional memory, but not a lot
        # Still in early stages, please report bugs
        # Please remove VotingPlugin_ from the placeholder listed here
        CachedPlaceholders: []
        #- Total_AllTime

#### View up to date placeholders in game with /av placeholders and /av placeholdersplayer (player) to get the list with all values.

#### PlaceHolders:  
    VotingPlugin_total - Month total
    VotingPlugin_alltimetotal - Alltime total
    VotingPlugin_lastmonthtotal - Last month total
    VotingPlugin_DisableBroadcast - Returns true/false if user has broadcast disabled
    VotingPlugin_MilestoneCount - User milestonecount
    VotingPlugin_VoteShopLimit_Diamond - User voteshop limit for diamond
    VotingPlugin_Total_AllTime - User total for AllTime
    VotingPlugin_Total_Monthly - User total for Monthly
    VotingPlugin_Total_Weekly - User total for Weekly
    VotingPlugin_Total_Daily - User total for Daily
    VotingPlugin_BestDailyTotal - Best daily total
    VotingPlugin_BestWeeklyTotal - Best weekly total
    VotingPlugin_BestMonthlyTotal - Best monthly total
    VotingPlugin_DailyVoteStreak - Current daily votestreak
    VotingPlugin_WeeklyVoteStreak - Current weekly votestreak
    VotingPlugin_MonthVoteStreak - Current month votestreak
    VotingPlugin_BestDailyVoteStreak - Best daily votestreak
    VotingPlugin_BestWeeklyVoteStreak - Best weekly votestreak
    VotingPlugin_BestMonthVoteStreak - Best month votestreak
    VotingPlugin_Points - User points
    VotingPlugin_Points_Format - User points
    VotingPlugin_CanVote - Return true/false if player can vote on all sites
    VotingPlugin_CanVoteSites - Return number of votesites available
    VotingPlugin_Next_AnySite - How long until user can vote on anysite
    VotingPlugin_Next_VOTESITE - How long until user can vote on VOTESITE
    VotingPlugin_Last_VOTESITE - How long ago user voted on VOTESITE
    VotingPlugin_CanVote_VOTESITE - Whether or not player can vote on VOTESITE
    VotingPlugin_Top_All_Position - Get user top voter position
    VotingPlugin_Top_Month_Position - Get user top voter position
    VotingPlugin_Top_Week_Position - Get user top voter position
    VotingPlugin_Top_Daily_Position - Get user top voter position
    VotingPlugin_VotePartyContributedVotes - See vote party placeholders contributed
    VotingPlugin_Top_AllVotes_# - Get user votes at position in top voter
    VotingPlugin_Top_All_# - Get user at postion in top voter
    VotingPlugin_Top_Month_# - Get user at position in top voter
    VotingPlugin_Top_MonthVotes_# - Get user votes at position in top voter
    VotingPlugin_Top_Week_# - Get user at postion in top voter
    VotingPlugin_Top_WeekVotes_# - Get user votes at position in top voter
    VotingPlugin_Top_Daily_# - Get user at postion in top voter
    VotingPlugin_Top_DailyVotes_# - Get user votes at position in top voter
    VotingPlugin_VotePartyVotesCurrent - Current amount of voteparty votes
    VotingPlugin_VotePartyVotesNeeded - Voteparty votes needed
    VotingPlugin_VotePartyVotesRequired - Amount of votes needed for voteparty
    VotingPlugin_BungeeVotePartyVotesCurrent - Current amount of bungee voteparty votes
    VotingPlugin_BungeeVotePartyVotesNeeded - Voteparty bungee votes needed
    VotingPlugin_BungeeVotePartyVotesRequired - Amount of votes needed for bungee  voteparty
    VotingPlugin_GlobalMonthTotal - Global month total
    VotingPlugin_GlobalAllTimeTotal - Global alltime total
    VotingPlugin_GlobalWeeklyTotal - Global weekly total
    VotingPlugin_GlobalDailyTotal - Global daily total
    VotingPlugin_TimeUntilDayReset - Time until plugin time day changes
