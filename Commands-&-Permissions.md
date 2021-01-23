## Commands and Permissions (From /av perms, use /av perms (player) to see what the specific player has):

| splits permissions up, meaning it can be either one before/after the |

    Command
      Permissions (seperated by |
      Help messasge

    /vote SetPrimaryAccount (player)
      Permissions: VotingPlugin.Commands.Vote.SetPrimaryAccount|VotingPlugin.Mod
      Help Message: Set primary account
    /vote Help/?
      Permissions: VotingPlugin.Commands.Vote.Help|VotingPlugin.Player
      Help Message: View help page
    /vote Help/? (number)
      Permissions: VotingPlugin.Commands.Vote.Help|VotingPlugin.Player
      Help Message: View help page
    /vote Shop
      Permissions: VotingPlugin.Commands.Vote.Shop|VotingPlugin.Player
      Help Message: Open VoteShop GUI
    /vote Shop (Text)
      Permissions: VotingPlugin.Commands.Vote.Shop|VotingPlugin.Player
      Help Message: Open VoteShop GUI
    /vote URL
      Permissions: VotingPlugin.Commands.Vote.URL|VotingPlugin.Player
      Help Message: Open VoteURL GUI
    /vote URL (SiteName)
      Permissions: VotingPlugin.Commands.Vote.URL.VoteSite
      Help Message: Open VoteURL GUI for VoteSite
    /vote Last (player)
      Permissions: VotingPlugin.Commands.Vote.Last.Other|VotingPlugin.Mod
      Help Message: See other players last votes
    /vote Last
      Permissions: VotingPlugin.Commands.Vote.Last|VotingPlugin.Player
      Help Message: See your last votes
    /vote ToggleBroadcast
      Permissions: VotingPlugin.Commands.Vote.ToggleBroadcast|VotingPlugin.Player
      Help Message: Toggle whether or not you will recieve vote broadcasts
    /vote Next (player)
      Permissions: VotingPlugin.Commands.Vote.Next.Other|VotingPlugin.Mod
      Help Message: See other players next votes
    /vote Points (player)
      Permissions: VotingPlugin.Commands.Vote.Points.Other|VotingPlugin.Mod
      Help Message: View pints of other player
    /vote Points
      Permissions: VotingPlugin.Commands.Vote.Points|VotingPlugin.Player
      Help Message: View your points
    /vote Next
      Permissions: VotingPlugin.Commands.Vote.Next|VotingPlugin.Player
      Help Message: See your next votes
    /vote GUI
      Permissions: VotingPlugin.Commands.Vote.GUI|VotingPlugin.Player
      Help Message: Open VoteGUI
    /vote GUI (player)
      Permissions: VotingPlugin.Commands.Vote.GUI.Other|VotingPlugin.Mod
      Help Message: Open VoteGUI
    /vote Top
      Permissions: VotingPlugin.Commands.Vote.Top|VotingPlugin.Player
      Help Message: Open list of Top Voters
    /vote Top All
      Permissions: VotingPlugin.Commands.Vote.Top.All|VotingPlugin.Player
      Help Message: Open page of Top Voters
    /vote Top All (number)
      Permissions: VotingPlugin.Commands.Vote.Top.All|VotingPlugin.Player
      Help Message: Open page of Top Voters
    /vote Top Daily
      Permissions: VotingPlugin.Commands.Vote.Top.Daily|VotingPlugin.Player
      Help Message: Open page of Top Voters
    /vote Top Daily (number)
      Permissions: VotingPlugin.Commands.Vote.Top.Daily|VotingPlugin.Player
      Help Message: Open page of Top Voters
    /vote Top Monthly
      Permissions: VotingPlugin.Commands.Vote.Top.Monthly|VotingPlugin.Player
      Help Message: Open page of Top Voters
    /vote Top Monthly (number)
      Permissions: VotingPlugin.Commands.Vote.Top.Monthly|VotingPlugin.Player
      Help Message: Open page of Top Voters
    /vote Top Weekly
      Permissions: VotingPlugin.Commands.Vote.Top.Weekly|VotingPlugin.Player
      Help Message: Open page of Top Voters
    /vote Top Weekly (number)
      Permissions: VotingPlugin.Commands.Vote.Top.Weekly|VotingPlugin.Player
      Help Message: Open page of Top Voters
    /vote Top (number)
      Permissions: VotingPlugin.Commands.Vote.Top|VotingPlugin.Player
      Help Message: Open page of Top Voters
    /vote Party
      Permissions: VotingPlugin.Commands.Vote.Party|VotingPlugin.Player
      Help Message: View current amount of votes and how many more needed
    /vote Today (number)
      Permissions: VotingPlugin.Commands.Vote.Today|VotingPlugin.Player
      Help Message: Open page of who Voted Today
    /vote Today
      Permissions: VotingPlugin.Commands.Vote.Today|VotingPlugin.Player
      Help Message: View who list of who voted today
    /vote Total All
      Permissions: VotingPlugin.Commands.Vote.Total.All|VotingPlugin.Player
      Help Message: View server total votes
    /vote Total (player)
      Permissions: VotingPlugin.Commands.Vote.Total.Other|VotingPlugin.Mod
      Help Message: View other players total votes
    /vote Total
      Permissions: VotingPlugin.Commands.Vote.Total|VotingPlugin.Player
      Help Message: View your total votes
    /vote Best
      Permissions: VotingPlugin.Commands.Vote.Best|VotingPlugin.Player
      Help Message: View your best voting
    /vote Best (player)
      Permissions: VotingPlugin.Commands.Vote.Best.Other|VotingPlugin.Mod
      Help Message: View someone's best voting
    /vote Streak
      Permissions: VotingPlugin.Commands.Vote.Streak|VotingPlugin.Player
      Help Message: View your voting streak
    /vote Streak (player)
      Permissions: VotingPlugin.Commands.Vote.Streak.Other|VotingPlugin.Mod
      Help Message: View someone's voting streak
    /vote
      Permissions: VotingPlugin.Commands.Vote|VotingPlugin.Player
      Help Message: See voting URLs
    /vote List/All
      Permissions: VotingPlugin.Commands.Vote.List|VotingPlugin.Player
      Help Message: See voting URLs
    /vote token
      Permissions: votingplugin.commands.vote.token
      Help Message: See tokens
    /vote Choices
      Permissions: VotingPlugin.Choices|VotingPlugin.Player
      Help Message: Let user select his choice reward
    /vote Choices SetPreference (ChoiceReward)
      Permissions: VotingPlugin.ChoicesPreference|VotingPlugin.Player
      Help Message: Let user pick his choice preferences
    /vote Choices SetPreference (ChoiceReward) (String)
      Permissions: VotingPlugin.ChoicesPreference|VotingPlugin.Player
      Help Message: Let user pick his choice preferences
    /av CurrentPluginTime
      Permissions: VotingPlugin.Commands.AdminVote.CurrentPluginTime|VotingPlugin.Admin
      Help Message: Current plugin time
    /av User (player) SetPoints (number)
      Permissions: VotingPlugin.Commands.AdminVote.SetPoints|VotingPlugin.Admin
      Help Message: Set players voting points
    /av ResyncMilestones
      Permissions: VotingPlugin.Commands.AdminVote.ResyncMilestones|VotingPlugin.Admin
      Help Message: Resync Milestones
    /av ResyncMilestonesAlreadyGiven
      Permissions: VotingPlugin.Commands.AdminVote.ResyncMilestonesGiven|VotingPlugin.Admin
      Help Message: Resync Milestones already given
    /av ResetPoints
      Permissions: VotingPlugin.Commands.AdminVote.ResetPoints|VotingPlugin.Admin
      Help Message: Clears all points of all players
    /av ResyncMilestones (player)
      Permissions: VotingPlugin.Commands.AdminVote.SetResyncMilestones|VotingPlugin.Admin
      Help Message: Resync Milestones
    /av User (player) AddPoints (number)
      Permissions: VotingPlugin.Commands.AdminVote.AddPoints|VotingPlugin.Admin
      Help Message: Add to players voting points
    /av User (player) RemovePoints (number)
      Permissions: VotingPlugin.Commands.AdminVote.RemovePoints|VotingPlugin.Admin
      Help Message: Remove voting points
    /av Help/?
      Permissions: VotingPlugin.Commands.AdminVote.Help|VotingPlugin.Admin
      Help Message: See this page
    /av ServiceSites/Status
      Permissions: VotingPlugin.Commands.AdminVote.ServiceSites|VotingPlugin.Admin
      Help Message: See a list of all service sites the server got
    /av Help/? (number)
      Permissions: VotingPlugin.Commands.AdminVote.Help|VotingPlugin.Admin
      Help Message: See this page
    /av Perms
      Permissions: VotingPlugin.Commands.AdminVote.Perms|VotingPlugin.Admin
      Help Message: List permissions
    /av Perms (Number)
      Permissions: VotingPlugin.Commands.AdminVote.Perms|VotingPlugin.Admin
      Help Message: List permissions
    /av PermsPlayer (Player)
      Permissions: VotingPlugin.Commands.AdminVote.Perms.Other|VotingPlugin.Admin
      Help Message: List permissions from the plugin the player has
    /av PermsPlayer (Player) (Number)
      Permissions: VotingPlugin.Commands.AdminVote.Perms.Other|VotingPlugin.Admin
      Help Message: List permissions from the plugin the player has
    /av Perms (Number) (Player)
      Permissions: VotingPlugin.Commands.AdminVote.Perms.Other|VotingPlugin.Admin
      Help Message: List permissions from the plugin the specificed player has
    /av PermsDebug
      Permissions: VotingPlugin.Commands.AdminVote.PermsDebug
      Help Message: Dev permission list, generate this list, requires dev debug
    /av Reload
      Permissions: VotingPlugin.Commands.AdminVote.Reload|VotingPlugin.Admin
      Help Message: Reload plugin, will not reload user storage
    /av ReloadAll
      Permissions: VotingPlugin.Commands.AdminVote.Reload|VotingPlugin.Admin
      Help Message: Reload plugin, including user storage
    /av Version
      Permissions: VotingPlugin.Commands.AdminVote.Version|VotingPlugin.Admin
      Help Message: List version info
    /av Sites
      Permissions: VotingPlugin.Commands.AdminVote.Sites|VotingPlugin.Admin
      Help Message: List VoteSites
    /av GUI
      Permissions: VotingPlugin.Commands.AdminVote.GUI|VotingPlugin.Admin
      Help Message: Admin GUI
    /av Sites (sitename)
      Permissions: VotingPlugin.Commands.AdminVote.Sites.Site|VotingPlugin.Admin
      Help Message: View Site Info
    /av UUID (player)
      Permissions: VotingPlugin.Commands.AdminVote.UUID|VotingPlugin.Admin
      Help Message: View UUID of player
    /av PlayerName (uuid)
      Permissions: VotingPlugin.Commands.AdminVote.PlayerName|VotingPlugin.Admin
      Help Message: View PlayerName of player
    /av ClearTotal
      Permissions: VotingPlugin.Commands.AdminVote.ClearTotal.All|VotingPlugin.Admin
      Help Message: Reset totals for all players
    /av ClearOfflineRewards
      Permissions: VotingPlugin.Commands.AdminVote.ClearOfflineRewards|VotingPlugin.Admin
      Help Message: Reset offline votes/rewards
    /av ConvertFromData (userstorage)
      Permissions: VotingPlugin.Commands.AdminVote.ConvertFromData
      Help Message: Convert from selected user storage to current user storage
    /av User (player) SetTotal AllTime (number)
      Permissions: VotingPlugin.Commands.AdminVote.SetTotal.AllTime|VotingPlugin.Admin
      Help Message: Set AllTime totals for player
    /av User (player) AddTotal AllTime (number)
      Permissions: VotingPlugin.Commands.AdminVote.AddTotal.AllTime|VotingPlugin.Admin
      Help Message: Add AllTime totals for player
    /av User (player) SetTotal Daily (number)
      Permissions: VotingPlugin.Commands.AdminVote.SetTotal.Daily|VotingPlugin.Admin
      Help Message: Set Daily totals for player
    /av User (player) AddTotal Daily (number)
      Permissions: VotingPlugin.Commands.AdminVote.AddTotal.Daily|VotingPlugin.Admin
      Help Message: Add Daily totals for player
    /av User (player) SetTotal Monthly (number)
      Permissions: VotingPlugin.Commands.AdminVote.SetTotal.Monthly|VotingPlugin.Admin
      Help Message: Set Monthly totals for player
    /av User (player) AddTotal Monthly (number)
      Permissions: VotingPlugin.Commands.AdminVote.AddTotal.Monthly|VotingPlugin.Admin
      Help Message: Add Monthly totals for player
    /av User (player) SetTotal Weekly (number)
      Permissions: VotingPlugin.Commands.AdminVote.SetTotal.Weekly|VotingPlugin.Admin
      Help Message: Set Weekly totals for player
    /av User (player) AddTotal Weekly (number)
      Permissions: VotingPlugin.Commands.AdminVote.AddTotal.Weekly|VotingPlugin.Admin
      Help Message: Add Weekly totals for player
    /av User (player) ClearTotal
      Permissions: VotingPlugin.Commands.AdminVote.ClearTotal|VotingPlugin.Admin
      Help Message: Clear Totals for player
    /av User (player) AddMilestoneCount (number)
      Permissions: VotingPlugin.Commands.AdminVote.AddMilestoneCount|VotingPlugin.Admin
      Help Message: Add milestonecount
    /av User (player) SetMilestoneCount (number)
      Permissions: VotingPlugin.Commands.AdminVote.SetMilestoneCount|VotingPlugin.Admin
      Help Message: Set milestonecount
    /av Vote (player) (Sitename)
      Permissions: VotingPlugin.Commands.AdminVote.Vote|VotingPlugin.Admin
      Help Message: Trigger manual vote
    /av User (Player) ForceVote (Sitename)
      Permissions: VotingPlugin.Commands.AdminVote.Vote|VotingPlugin.Admin
      Help Message: Trigger manual vote
    /av VoteSite (sitename) Create
      Permissions: VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
      Help Message: Create VoteSite
    /av Config TempDebug
      Permissions: VotingPlugin.Commands.AdminVote.Config.Edit|VotingPlugin.Admin
      Help Message: Enable debug, effective until reload/restart
    /av Config Update
      Permissions: VotingPlugin.Commands.AdminVote.Config.Edit|VotingPlugin.Admin
      Help Message: Updates config with missing values
    /av Config TempExtraDebug
      Permissions: VotingPlugin.Commands.AdminVote.Config.Edit|VotingPlugin.Admin
      Help Message: Enable extra debug, effective until reload/restart
    /av VoteSite (sitename) SetServiceSite (string)
      Permissions: VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
      Help Message: Set VoteSite SerivceSite
    /av VoteSite (sitename) SetVoteURL (string)
      Permissions: VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
      Help Message: Set VoteSite VoteURL
    /av VoteSite (sitename) SetPriority (number)
      Permissions: VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
      Help Message: Set VoteSite Priority
    /av VoteSite (sitename) SetVoteDelay (number)
      Permissions: VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
      Help Message: Set VoteSite VoteDelay
    /av UpdateCheck
      Permissions: VotingPlugin.Commands.AdminVote.UpdateCheck|VotingPlugin.Admin
      Help Message: Check for update
    /av VoteSite (sitename) SetEnabled (boolean)
      Permissions: VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
      Help Message: Set VoteSite Enabled
    /av VoteSite (sitename) Check
      Permissions: VotingPlugin.Commands.AdminVote.VoteSite.Check|VotingPlugin.Admin
      Help Message: Check to see if VoteSite is valid
    /av BackgroundUpdate
      Permissions: VotingPlugin.Commands.AdminVote.BackgroundUpdate|VotingPlugin.Admin
      Help Message: Force a background update
    /av SetVotePartyCount (number)
      Permissions: VotingPlugin.Commands.AdminVote.SetVotePartyCount|VotingPlugin.Admin
      Help Message: Set voteparty count
    /av ClearOfflineVotes
      Permissions: VotingPlugin.Commands.AdminVote.ClearOfflineVotes|VotingPlugin.Admin
      Help Message: Clear all offline votes
    /av Test (Player) (sitename) (number)
      Permissions: VotingPlugin.Commands.AdminVote.Test|VotingPlugin.Admin
      Help Message: Test voting times
    /av TestReward (Player) (reward) (number)
      Permissions: VotingPlugin.Commands.AdminVote.TestReward|VotingPlugin.Admin
      Help Message: Test reward times
    /av Placeholders
      Permissions: VotingPlugin.Commands.AdminVote.Placeholders|VotingPlugin.Admin
      Help Message: See possible placeholderapi placeholders
    /av ForceVoteParty
      Permissions: VotingPlugin.Commands.AdminVote.ForceVoteParty|VotingPlugin.Admin
      Help Message: Force a voteparty reward, resets vote count
    /av VotePartyExtraRequired (Number)
      Permissions: VotingPlugin.Commands.AdminVote.VoteParty.SetExtraRequired|VotingPlugin.Admin
      Help Message: Force a voteparty reward, resets vote count
    /av User (player) ForceVoteShop (VoteShop)
      Permissions: VotingPlugin.Commands.AdminVote.ForceVoteShop|VotingPlugin.Admin
      Help Message: Force a voteshop reward
    /av User (player) ForceMilestone (Number)
      Permissions: VotingPlugin.Commands.AdminVote.ForceMilestone|VotingPlugin.Admin
      Help Message: Force a milestone
    /av User (player) ForceTopVoter Daily (Number)
      Permissions: VotingPlugin.Commands.AdminVote.ForceTopVoter.Daily|VotingPlugin.Admin
      Help Message: Force a top voter reward
    /av User (player) ForceVoteStreak Day (Number)
      Permissions: VotingPlugin.Commands.AdminVote.ForceVoteStreak|VotingPlugin.Admin
      Help Message: Force a votestreak reward for Day
    /av User (player) ForceTopVoter Weekly (Number)
      Permissions: VotingPlugin.Commands.AdminVote.ForceTopVoter.Weekly|VotingPlugin.Admin
      Help Message: Force a top voter reward
    /av User (player) ForceVoteStreak Week (Number)
      Permissions: VotingPlugin.Commands.AdminVote.ForceVoteStreak|VotingPlugin.Admin
      Help Message: Force a votestreak reward for Week
    /av User (player) ForceTopVoter Monthly (Number)
      Permissions: VotingPlugin.Commands.AdminVote.ForceTopVoter.Monthly|VotingPlugin.Admin
      Help Message: Force a top voter reward
    /av User (player) ForceVoteStreak Month (Number)
      Permissions: VotingPlugin.Commands.AdminVote.ForceVoteStreak|VotingPlugin.Admin
      Help Message: Force a votestreak reward for Month
    /av User (player) ForceCumulative (Number)
      Permissions: VotingPlugin.Commands.AdminVote.ForceCumulative|VotingPlugin.Admin
      Help Message: Force a cumulative reward
    /av User (player) ForceAllSites
      Permissions: VotingPlugin.Commands.AdminVote.ForceAllSites|VotingPlugin.Admin
      Help Message: Force a allsites reward
    /av User (player) ForceFirstVote
      Permissions: VotingPlugin.Commands.AdminVote.ForceFirstVote|VotingPlugin.Admin
      Help Message: Force a firstvote reward
    /av Placeholders (player)
      Permissions: VotingPlugin.Commands.AdminVote.Placeholders.Players|VotingPlugin.Admin
      Help Message: See possible placeholderapi placeholders with player values
    /av
      Permissions: VotingPlugin.Commands.AdminVote|VotingPlugin.Admin
      Help Message: Base command
    /av RunCMD All (List)
      Permissions: VotingPlugin.RunCMD.All|VotingPlugin.Admin
      Help Message: Run command for every user, use (player) for player
    /av GiveAll (reward)
      Permissions: VotingPlugin.GiveAll|VotingPlugin.Admin
      Help Message: Give all users a reward
    /av GiveAllOnline (reward)
      Permissions: VotingPlugin.GiveAllOnline|VotingPlugin.Admin
      Help Message: Give all users a reward
    /av GiveReward (Player) (Reward)
      Permissions: VotingPlugin.GiveReward|VotingPlugin.Admin
      Help Message: Give a player a reward file
    /av User (Player) ForceReward (Reward)
      Permissions: VotingPlugin.GiveReward|VotingPlugin.Admin
      Help Message: Give a player a reward file
    /av GiveReward (Player) (Reward) (Text) (Text)
      Permissions: VotingPlugin.GiveReward|VotingPlugin.Admin
      Help Message: Give a player a reward file and set a placeholder
    /av Report
      Permissions: VotingPlugin.Report|VotingPlugin.Admin
      Help Message: Create Report File
    /av GUI
      Permissions: VotingPlugin.AdminGUI|VotingPlugin.Admin
      Help Message: Open AdminGUI
    /av Rewards
      Permissions: VotingPlugin.RewardEdit|VotingPlugin.Admin
      Help Message: Open RewardGUI
    /av User
      Permissions: VotingPlugin.UserEdit|VotingPlugin.Admin
      Help Message: Open UserGUI
    /av User (Player)
      Permissions: VotingPlugin.UserEdit|VotingPlugin.Admin
      Help Message: Open UserGUI
    /av Report
      Permissions: VotingPlugin.Report|VotingPlugin.Admin
      Help Message: Create a zip file to send for debuging
    /av UserRemove (uuid)
      Permissions: VotingPlugin.UserRemove|VotingPlugin.Admin
      Help Message: Remove User
    /av ClearCache
      Permissions: VotingPlugin.ClearCache|VotingPlugin.Admin
      Help Message: Clear MySQL Cache
    /av Purge
      Permissions: VotingPlugin.Purge|VotingPlugin.Admin
      Help Message: Purge Data
    /av Download
      Permissions: VotingPlugin.Download|VotingPlugin.Admin
      Help Message: Download from spigot
    /av DownloadJenkins
      Permissions: VotingPlugin.Download|VotingPlugin.Admin
      Help Message: Download from jenkins. Please use at your own risk
    /av ForceTimeChanged (TimeType)
      Permissions: VotingPlugin.ForceTimeChange|VotingPlugin.Admin
      Help Message: Force time change, use at your own risk!
    /av Javascript (List)
      Permissions: VotingPlugin.Javascript|VotingPlugin.Admin
      Help Message: Execute javascript
    /av SetRequestMethod (RequestMethod)
      Permissions: VotingPlugin.SetRequestMethod|VotingPlugin.Admin
      Help Message: SetRequestMethod
    /av SetRequestMethod
      Permissions: VotingPlugin.SetRequestMethod|VotingPlugin.Admin
      Help Message: SetRequestMethod
    /av User All SetData (text) (text)
      Permissions: VotingPlugin.SetAllData|VotingPlugin.Admin
      Help Message: Set all users data
    /av User (player) SetData (text) (text)
      Permissions: VotingPlugin.SetData|VotingPlugin.Admin
      Help Message: Set user data
    /av User (Player) ViewData
      Permissions: VotingPlugin.ViewData|VotingPlugin.Admin
      Help Message: View playerdata
    /av Choices SetPreference (ChoiceReward) (String) (Player)
      Permissions: VotingPlugin.ChoicesSetPreferenceOther|VotingPlugin.Admin
      Help Message: Let user pick his choice preferences
    VotingPlugin.Player : Allows basic access player commands
    VotingPlugin.Mod : Allows mod commands
    VotingPlugin.Admin : Allows admincommands
    VotingPlugin.Login.RemindVotes : Allows players to get remined on login if they can vote
    VotingPlugin.Admin.Debug : Permission to view debug info ingame
    VotingPlugin.Signs.Create : Allows access to create signs
    VotingPlugin.TopVoter.Ignore : Allows you to be exempt from top voter
    VotingPlugin.NoRemind : Ignore vote reminding
    VotingPlugin.Sign.Create : Permission to create sign
    VotingPlugin.Admin.GenerateServiceSite : Permission for generating votesite message
    VotingPlugin.Login.RemindVotes.Any : Remind if player can vote on any website, rather than all

## Bungee:

    /votingpluginbungee vote (player) (site)
    /votingpluginbungee status
    /votingpluginbungee help