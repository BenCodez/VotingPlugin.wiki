## Commands and Permissions (From /av perms, use /av perms (player) to see what the specific player has):

| splits permissions up, meaning it can be either one before/after the |

    /vote Help/? : VotingPlugin.Commands.Vote.Help|VotingPlugin.Player
    /vote Shop : VotingPlugin.Commands.Vote.Shop|VotingPlugin.Player
    /vote URL : VotingPlugin.Commands.Vote.URL|VotingPlugin.Player
    /vote URL (SiteName) : VotingPlugin.Commands.Vote.URL.VoteSite|VotingPlugin.Player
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
    /vote Choices : VotingPlugin.Choices|VotingPlugin.Player
    /vote Choices SetPreference (ChoiceReward) : VotingPlugin.ChoicesPreference|VotingPlugin.Player
    /vote Choices SetPreference (ChoiceReward) (String) : VotingPlugin.ChoicesPreference|VotingPlugin.Player
    /vote Choices SetPreference (ChoiceReward) (String) (Player) : VotingPlugin.ChoicesSetPreferenceOther|VotingPlugin.Player
    /av ConvertFrom GAL : VotingPlugin.Commands.AdminVote.ConvertFrom.GAL|VotingPlugin.Admin
    /av ConvertFrom VoteRoulette : VotingPlugin.Commands.AdminVote.ConvertFrom.GAL|VotingPlugin.Admin
    /av ConvertFrom SuperbVote : VotingPlugin.Commands.AdminVote.ConvertFrom.SuperbVote|VotingPlugin.Admin
    /av SetPoints (player) (number) : VotingPlugin.Commands.AdminVote.SetPoints|VotingPlugin.Admin
    /av ResyncMilestones : VotingPlugin.Commands.AdminVote.SetResyncMilestones|VotingPlugin.Admin
    /av AddPoints (player) (number) : VotingPlugin.Commands.AdminVote.AddPoints|VotingPlugin.Admin
    /av RemovePoints (player) (number) : VotingPlugin.Commands.AdminVote.RemovePoints|VotingPlugin.Admin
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
    /av SetTotal Month (player) (number) : VotingPlugin.Commands.AdminVote.SetTotal.Month|VotingPlugin.Admin
    /av SetTotal AllTime (player) (number) : VotingPlugin.Commands.AdminVote.SetTotal.AllTime|VotingPlugin.Admin
    /av SetTotal Week (player) (number) : VotingPlugin.Commands.AdminVote.SetTotal.Week|VotingPlugin.Admin
    /av SetTotal Day (player) (number) : VotingPlugin.Commands.AdminVote.SetTotal.Day|VotingPlugin.Admin
    /av ClearTotal (player) : VotingPlugin.Commands.AdminVote.ClearTotal|VotingPlugin.Admin
    /av AddTotal Month (player) (number) : VotingPlugin.Commands.AdminVote.AddTotal.Month|VotingPlugin.Admin
    /av AddTotal AllTime (player) (number) : VotingPlugin.Commands.AdminVote.AddTotal.AllTime|VotingPlugin.Admin
    /av AddTotal Week (player) (number) : VotingPlugin.Commands.AdminVote.AddTotal.Week|VotingPlugin.Admin
    /av AddTotal Day (player) (number) : VotingPlugin.Commands.AdminVote.AddTotal.Day|VotingPlugin.Admin
    /av AddMilestoneCount (player) (number) : VotingPlugin.Commands.AdminVote.AddMilestoneCount|VotingPlugin.Admin
    /av SetMilestoneCount (player) (number) : VotingPlugin.Commands.AdminVote.SetMilestoneCount|VotingPlugin.Admin
    /av Vote (player) (Sitename) : VotingPlugin.Commands.AdminVote.Vote|VotingPlugin.Admin
    /av VoteSite (sitename) Create : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av Config SetDebug (boolean) : VotingPlugin.Commands.AdminVote.Config.Edit|VotingPlugin.Admin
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
    /av Placeholders : VotingPlugin.Commands.AdminVote.Placeholders|VotingPlugin.Admin
    /av ForceVoteParty : VotingPlugin.Commands.AdminVote.ForceVoteParty|VotingPlugin.Admin
    /av ForceMilestone (Number) (Player) : VotingPlugin.Commands.AdminVote.ForceMilestone|VotingPlugin.Admin
    /av ForceCummulative (Number) (Player) : VotingPlugin.Commands.AdminVote.ForceCummulative|VotingPlugin.Admin
    /av ForceAllSites (Player) : VotingPlugin.Commands.AdminVote.ForceAllSites|VotingPlugin.Admin
    /av ForceFirstVote (Player) : VotingPlugin.Commands.AdminVote.ForceFirstVote|VotingPlugin.Admin
    /av ForceVoteStreak (Text) (Number) (Player) : VotingPlugin.Commands.AdminVote.ForceVoteStreak|VotingPlugin.Admin
    /av Placeholders (player) : VotingPlugin.Commands.AdminVote.Placeholders.Players|VotingPlugin.Admin
    /av  : VotingPlugin.Commands.AdminVote|VotingPlugin.Admin
    /av GiveAll (reward) : VotingPlugin.GiveAll|VotingPlugin.Admin
    /av GiveAllOnline (reward) : VotingPlugin.GiveAllOnline|VotingPlugin.Admin
    /av GiveReward (Reward) (Player) : VotingPlugin.GiveReward|VotingPlugin.Admin
    /av Report : VotingPlugin.Report|VotingPlugin.Admin
    /av GUI : VotingPlugin.AdminGUI|VotingPlugin.Admin
    /av Rewards : VotingPlugin.RewardEdit|VotingPlugin.Admin
    /av Users : VotingPlugin.UserEdit|VotingPlugin.Admin
    /av Users (Player) : VotingPlugin.UserEdit|VotingPlugin.Admin
    /av UserEditValue (player) (string) (string) : VotingPlugin.UserEditValue|VotingPlugin.Admin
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
    VotingPlugin.Player
    VotingPlugin.Mod
    VotingPlugin.Admin
    VotingPlugin.Login.RemindVotes
    VotingPlugin.Admin.Debug
    VotingPlugin.Signs.Create
    VotingPlugin.TopVoter.Ignore
    VotingPlugin.NoRemind
    VotingPlugin.Sign.Create
