## Commands and Permissions (From /av perms, use /av perms (player) to see what the specific player has):

| splits permissions up, meaning it can be either one before/after the |

    Command : Permissions (seperated by |)
    /vote Help/? : VotingPlugin.Commands.Vote.Help|VotingPlugin.Player
    /vote Shop : VotingPlugin.Commands.Vote.Shop|VotingPlugin.Player
    /vote Shop (Text) : VotingPlugin.Commands.Vote.Shop|VotingPlugin.Player
    /vote URL : VotingPlugin.Commands.Vote.URL|VotingPlugin.Player
    /vote URL (SiteName) : VotingPlugin.Commands.Vote.URL.VoteSite
    /vote Reward : VotingPlugin.Commands.Vote.Reward|VotingPlugin.Player
    /vote Reward (SiteName) : VotingPlugin.Commands.Vote.Reward|VotingPlugin.Player
    /vote Last (player) : VotingPlugin.Commands.Vote.Last.Other|VotingPlugin.Mod
    /vote Last : VotingPlugin.Commands.Vote.Last|VotingPlugin.Player
    /vote ToggleBroadcast : VotingPlugin.Commands.Vote.ToggleBroadcast|VotingPlugin.Player
    /vote Next (player) : VotingPlugin.Commands.Vote.Next.Other|VotingPlugin.Mod
    /vote Points (player) : VotingPlugin.Commands.Vote.Points.Other|VotingPlugin.Mod
    /vote Points : VotingPlugin.Commands.Vote.Points|VotingPlugin.Player
    /vote Next : VotingPlugin.Commands.Vote.Next|VotingPlugin.Player
    /vote GUI : VotingPlugin.Commands.Vote.GUI|VotingPlugin.Player
    /vote GUI (player) : VotingPlugin.Commands.Vote.GUI.Other|VotingPlugin.Mod
    /vote Top : VotingPlugin.Commands.Vote.Top|VotingPlugin.Player
    /vote Top (number) : VotingPlugin.Commands.Vote.Top|VotingPlugin.Player
    /vote Top (number) Monthly : VotingPlugin.Commands.Vote.Top.Monthly|VotingPlugin.Player
    /vote Top (number) All : VotingPlugin.Commands.Vote.Top.All|VotingPlugin.Player
    /vote Top (number) Weekly : VotingPlugin.Commands.Vote.Top.Weekly|VotingPlugin.Player
    /vote Top (number) Daily : VotingPlugin.Commands.Vote.Top.Daily|VotingPlugin.Player
    /vote Party : VotingPlugin.Commands.Vote.Party|VotingPlugin.Player
    /vote Today (number) : VotingPlugin.Commands.Vote.Today|VotingPlugin.Player
    /vote Today : VotingPlugin.Commands.Vote.Today|VotingPlugin.Player
    /vote Total All : VotingPlugin.Commands.Vote.Total.All|VotingPlugin.Player
    /vote Total (player) : VotingPlugin.Commands.Vote.Total.Other|VotingPlugin.Mod
    /vote Total : VotingPlugin.Commands.Vote.Total|VotingPlugin.Player
    /vote Best : VotingPlugin.Commands.Vote.Best|VotingPlugin.Player
    /vote Best (player) : VotingPlugin.Commands.Vote.Best.Other|VotingPlugin.Mod
    /vote Streak : VotingPlugin.Commands.Vote.Streak|VotingPlugin.Player
    /vote Streak (player) : VotingPlugin.Commands.Vote.Streak.Other|VotingPlugin.Mod
    /vote : VotingPlugin.Commands.Vote|VotingPlugin.Player
    /vote List/All : VotingPlugin.Commands.Vote.List|VotingPlugin.Player
    /vote Choices : VotingPlugin.Choices|VotingPlugin.Player
    /vote Choices SetPreference (ChoiceReward) : VotingPlugin.ChoicesPreference|VotingPlugin.Player
    /vote Choices SetPreference (ChoiceReward) (String) : VotingPlugin.ChoicesPreference|VotingPlugin.Player
    /vote Choices SetPreference (ChoiceReward) (String) (Player) : VotingPlugin.ChoicesSetPreferenceOther|VotingPlugin.Player
    /av CurrentPluginTime : VotingPlugin.Commands.AdminVote.CurrentPluginTime|VotingPlugin.Admin
    /av ConvertFrom GAL : VotingPlugin.Commands.AdminVote.ConvertFrom.GAL|VotingPlugin.Admin
    /av ConvertFrom VoteRoulette : VotingPlugin.Commands.AdminVote.ConvertFrom.GAL|VotingPlugin.Admin
    /av ConvertFrom SuperbVote : VotingPlugin.Commands.AdminVote.ConvertFrom.SuperbVote|VotingPlugin.Admin
    /av User (player) SetPoints (number) : VotingPlugin.Commands.AdminVote.SetPoints|VotingPlugin.Admin
    /av ResyncMilestones : VotingPlugin.Commands.AdminVote.ResyncMilestones|VotingPlugin.Admin
    /av ResyncMilestonesAlreadyGiven : VotingPlugin.Commands.AdminVote.ResyncMilestonesGiven|VotingPlugin.Admin
    /av ResetPoints : VotingPlugin.Commands.AdminVote.ResetPoints|VotingPlugin.Admin
    /av ResyncMilestones (player) : VotingPlugin.Commands.AdminVote.SetResyncMilestones|VotingPlugin.Admin
    /av User (player) AddPoints (number) : VotingPlugin.Commands.AdminVote.AddPoints|VotingPlugin.Admin
    /av User (player) RemovePoints (number) : VotingPlugin.Commands.AdminVote.RemovePoints|VotingPlugin.Admin
    /av Help/? : VotingPlugin.Commands.AdminVote.Help|VotingPlugin.Admin
    /av ServiceSites/Status : VotingPlugin.Commands.AdminVote.ServiceSites|VotingPlugin.Admin
    /av Help/? (number) : VotingPlugin.Commands.AdminVote.Help|VotingPlugin.Admin
    /av Perms : VotingPlugin.Commands.AdminVote.Perms|VotingPlugin.Admin
    /av Perms (OnlinePlayer) : VotingPlugin.Commands.AdminVote.Perms.Other|VotingPlugin.Admin
    /av Perms (OnlinePlayer) (Number) : VotingPlugin.Commands.AdminVote.Perms.Other|VotingPlugin.Admin
    /av Reload : VotingPlugin.Commands.AdminVote.Reload|VotingPlugin.Admin
    /av Version : VotingPlugin.Commands.AdminVote.Version|VotingPlugin.Admin
    /av Sites : VotingPlugin.Commands.AdminVote.Sites|VotingPlugin.Admin
    /av GUI : VotingPlugin.Commands.AdminVote.GUI|VotingPlugin.Admin
    /av Sites (sitename) : VotingPlugin.Commands.AdminVote.Sites.Site|VotingPlugin.Admin
    /av UUID (player) : VotingPlugin.Commands.AdminVote.UUID|VotingPlugin.Admin
    /av PlayerName (uuid) : VotingPlugin.Commands.AdminVote.PlayerName|VotingPlugin.Admin
    /av ClearTotal : VotingPlugin.Commands.AdminVote.ClearTotal.All|VotingPlugin.Admin
    /av ClearOfflineRewards : VotingPlugin.Commands.AdminVote.ClearOfflineRewards|VotingPlugin.Admin
    /av ConvertFromData (userstorage) : VotingPlugin.Commands.AdminVote.ConvertFromData
    /av User (player) SetTotal AllTime (number) : VotingPlugin.Commands.AdminVote.SetTotal.AllTime|VotingPlugin.Admin
    /av User (player) AddTotal AllTime (number) : VotingPlugin.Commands.AdminVote.AddTotal.AllTime|VotingPlugin.Admin
    /av User (player) SetTotal Monthly (number) : VotingPlugin.Commands.AdminVote.SetTotal.Monthly|VotingPlugin.Admin
    /av User (player) AddTotal Monthly (number) : VotingPlugin.Commands.AdminVote.AddTotal.Monthly|VotingPlugin.Admin
    /av User (player) SetTotal Weekly (number) : VotingPlugin.Commands.AdminVote.SetTotal.Weekly|VotingPlugin.Admin
    /av User (player) AddTotal Weekly (number) : VotingPlugin.Commands.AdminVote.AddTotal.Weekly|VotingPlugin.Admin
    /av User (player) SetTotal Daily (number) : VotingPlugin.Commands.AdminVote.SetTotal.Daily|VotingPlugin.Admin
    /av User (player) AddTotal Daily (number) : VotingPlugin.Commands.AdminVote.AddTotal.Daily|VotingPlugin.Admin
    /av User (player) ClearTotal : VotingPlugin.Commands.AdminVote.ClearTotal|VotingPlugin.Admin
    /av User (player) AddMilestoneCount (number) : VotingPlugin.Commands.AdminVote.AddMilestoneCount|VotingPlugin.Admin
    /av User (player) SetMilestoneCount (number) : VotingPlugin.Commands.AdminVote.SetMilestoneCount|VotingPlugin.Admin
    /av Vote (player) (Sitename) : VotingPlugin.Commands.AdminVote.Vote|VotingPlugin.Admin
    /av User (Player) ForceVote (Sitename) : VotingPlugin.Commands.AdminVote.Vote|VotingPlugin.Admin
    /av VoteSite (sitename) Create : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av Config TempDebug : VotingPlugin.Commands.AdminVote.Config.Edit|VotingPlugin.Admin
    /av Config Update : VotingPlugin.Commands.AdminVote.Config.Edit|VotingPlugin.Admin
    /av Config TempExtraDebug : VotingPlugin.Commands.AdminVote.Config.Edit|VotingPlugin.Admin
    /av VoteSite (sitename) SetServiceSite (string) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av VoteSite (sitename) SetVoteURL (string) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av VoteSite (sitename) SetPriority (number) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av VoteSite (sitename) SetVoteDelay (number) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av UpdateCheck : VotingPlugin.Commands.AdminVote.UpdateCheck|VotingPlugin.Admin
    /av VoteSite (sitename) SetEnabled (boolean) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av VoteSite (sitename) Check : VotingPlugin.Commands.AdminVote.VoteSite.Check|VotingPlugin.Admin
    /av BackgroundUpdate : VotingPlugin.Commands.AdminVote.BackgroundUpdate|VotingPlugin.Admin
    /av SetVotePartyCount (number) : VotingPlugin.Commands.AdminVote.SetVotePartyCount|VotingPlugin.Admin
    /av ClearOfflineVotes : VotingPlugin.Commands.AdminVote.ClearOfflineVotes|VotingPlugin.Admin
    /av Test (Player) (sitename) (number) : VotingPlugin.Commands.AdminVote.Test|VotingPlugin.Admin
    /av TestReward (Player) (reward) (number) : VotingPlugin.Commands.AdminVote.TestReward|VotingPlugin.Admin
    /av Placeholders : VotingPlugin.Commands.AdminVote.Placeholders|VotingPlugin.Admin
    /av ForceVoteParty : VotingPlugin.Commands.AdminVote.ForceVoteParty|VotingPlugin.Admin
    /av VotePartyExtraRequired (Number) : VotingPlugin.Commands.AdminVote.VoteParty.SetExtraRequired|VotingPlugin.Admin
    /av User (player) ForceVoteShop (VoteShop) : VotingPlugin.Commands.AdminVote.ForceVoteShop|VotingPlugin.Admin
    /av User (player) ForceMilestone (Number) : VotingPlugin.Commands.AdminVote.ForceMilestone|VotingPlugin.Admin
    /av User (player) ForceTopVoter Daily (Number) : VotingPlugin.Commands.AdminVote.ForceTopVoter.Daily|VotingPlugin.Admin
    /av User (player) ForceVoteStreak Day (Number) : VotingPlugin.Commands.AdminVote.ForceVoteStreak|VotingPlugin.Admin
    /av User (player) ForceTopVoter Weekly (Number) : VotingPlugin.Commands.AdminVote.ForceTopVoter.Weekly|VotingPlugin.Admin
    /av User (player) ForceVoteStreak Week (Number) : VotingPlugin.Commands.AdminVote.ForceVoteStreak|VotingPlugin.Admin
    /av User (player) ForceTopVoter Monthly (Number) : VotingPlugin.Commands.AdminVote.ForceTopVoter.Monthly|VotingPlugin.Admin
    /av User (player) ForceVoteStreak Month (Number) : VotingPlugin.Commands.AdminVote.ForceVoteStreak|VotingPlugin.Admin
    /av User (player) ForceCummulative (Number) : VotingPlugin.Commands.AdminVote.ForceCummulative|VotingPlugin.Admin
    /av User (player) ForceAllSites : VotingPlugin.Commands.AdminVote.ForceAllSites|VotingPlugin.Admin
    /av User (player) ForceFirstVote : VotingPlugin.Commands.AdminVote.ForceFirstVote|VotingPlugin.Admin
    /av Placeholders (player) : VotingPlugin.Commands.AdminVote.Placeholders.Players|VotingPlugin.Admin
    /av : VotingPlugin.Commands.AdminVote|VotingPlugin.Admin
    /av RunCMD All (List) : VotingPlugin.RunCMD.All|VotingPlugin.Admin
    /av GiveAll (reward) : VotingPlugin.GiveAll|VotingPlugin.Admin
    /av GiveAllOnline (reward) : VotingPlugin.GiveAllOnline|VotingPlugin.Admin
    /av GiveReward (Reward) (Player) : VotingPlugin.GiveReward|VotingPlugin.Admin
    /av GiveReward (Reward) (Player) (Text) (Text) : VotingPlugin.GiveReward|VotingPlugin.Admin
    /av Report : VotingPlugin.Report|VotingPlugin.Admin
    /av GUI : VotingPlugin.AdminGUI|VotingPlugin.Admin
    /av Rewards : VotingPlugin.RewardEdit|VotingPlugin.Admin
    /av User : VotingPlugin.UserEdit|VotingPlugin.Admin
    /av User (Player) : VotingPlugin.UserEdit|VotingPlugin.Admin
    /av Report : VotingPlugin.Report|VotingPlugin.Admin
    /av UserRemove (uuid) : VotingPlugin.UserRemove|VotingPlugin.Admin
    /av ClearCache : VotingPlugin.ClearCache|VotingPlugin.Admin
    /av Purge : VotingPlugin.Purge|VotingPlugin.Admin
    /av Download : VotingPlugin.Download|VotingPlugin.Admin
    /av DownloadJenkins : VotingPlugin.Download|VotingPlugin.Admin
    /av ForceTimeChanged (TimeType) : VotingPlugin.ForceTimeChange|VotingPlugin.Admin
    /av Javascript (List) : VotingPlugin.Javascript|VotingPlugin.Admin
    /av SetRequestMethod (RequestMethod) : VotingPlugin.SetRequestMethod|VotingPlugin.Admin
    /av SetRequestMethod : VotingPlugin.SetRequestMethod|VotingPlugin.Admin
    /av User All SetData (text) (text) : VotingPlugin.SetAllData|VotingPlugin.Admin
    /av User (player) SetData (text) (text) : VotingPlugin.SetData|VotingPlugin.Admin
    /av User (Player) ViewData : VotingPlugin.ViewData|VotingPlugin.Admin
    VotingPlugin.Player
    VotingPlugin.Mod
    VotingPlugin.Admin
    VotingPlugin.Login.RemindVotes
    VotingPlugin.Admin.Debug
    VotingPlugin.Signs.Create
    VotingPlugin.TopVoter.Ignore
    VotingPlugin.NoRemind
    VotingPlugin.Sign.Create
    VotingPlugin.Admin.GenerateServiceSite

## Bungee:

    /votingpluginbungee vote (player) (site)
    /votingpluginbungee status
    /votingpluginbungee help