## Commands and Permissions (From /av perms):

| splits permissions up, meaning it can be either one before/after the |

    /av AddPoints (Player) (Number) : VotingPlugin.Commands.AdminVote.AddPoints|VotingPlugin.Admin
    /av BackgroundUpdate : VotingPlugin.Commands.AdminVote.BackgroundUpdate|VotingPlugin.Admin
    /av ClearCache : VotingPlugin.ClearCache|VotingPlugin.Admin
    /av ClearTotal (Player) : VotingPlugin.Commands.AdminVote.ClearTotal|VotingPlugin.Admin
    /av ClearTotal : VotingPlugin.Commands.AdminVote.ClearTotal.All|VotingPlugin.Admin
    /av Config SetDebug (True/False) : VotingPlugin.Commands.AdminVote.Config.Edit|VotingPlugin.Admin
    /av ConvertFromData (userstorage) : VotingPlugin.Commands.AdminVote.ConvertFromData
    /av Download : VotingPlugin.Download|VotingPlugin.Admin
    /av ForceTimeChanged (TimeType) : VotingPlugin.ForceTimeChange|VotingPlugin.Admin
    /av GiveReward (Reward) (Player) : VotingPlugin.GiveReward|VotingPlugin.Admin
    /av GUI : VotingPlugin.AdminGUI|VotingPlugin.Admin
    /av GUI : VotingPlugin.Commands.AdminVote.GUI|VotingPlugin.Admin
    /av Help/? (Number) : VotingPlugin.Commands.AdminVote.Help|VotingPlugin.Admin
    /av Help/? : VotingPlugin.Commands.AdminVote.Help|VotingPlugin.Admin
    /av Perms : VotingPlugin.Commands.AdminVote.Perms|VotingPlugin.Admin
    /av Reload : VotingPlugin.Commands.AdminVote.Reload|VotingPlugin.Admin
    /av RemovePoints (player) (number) : VotingPlugin.Commands.AdminVote.RemovePoints|VotingPlugin.Admin
    /av Report : VotingPlugin.Commands.AdminVote.Report|VotingPlugin.Admin
    /av Report : VotingPlugin.Report|VotingPlugin.Admin
    /av Rewards (Reward) : VotingPlugin.RewardEdit|VotingPlugin.Admin
    /av Rewards : VotingPlugin.RewardEdit|VotingPlugin.Admin
    /av ServiceSites : VotingPlugin.Commands.AdminVote.ServiceSites|VotingPlugin.Admin
    /av SetPoints (Player) (Number) : VotingPlugin.Commands.AdminVote.SetPoints|VotingPlugin.Admin
    /av SetTotal AllTime (Player) (Number) : VotingPlugin.Commands.AdminVote.SetTotal.AllTime|VotingPlugin.Admin
    /av SetTotal Day (Player) (Number) : VotingPlugin.Commands.AdminVote.SetTotal.Day|VotingPlugin.Admin
    /av SetTotal Month (Player) (Number) : VotingPlugin.Commands.AdminVote.SetTotal.Month|VotingPlugin.Admin
    /av SetTotal Week (Player) (Number) : VotingPlugin.Commands.AdminVote.SetTotal.Week|VotingPlugin.Admin
    /av SetVotePartyCount (number) : VotingPlugin.Commands.AdminVote.SetVotePartyCount|VotingPlugin.Admin
    /av Sites (SiteName) : VotingPlugin.Commands.AdminVote.Sites.Site|VotingPlugin.Admin
    /av Sites : VotingPlugin.Commands.AdminVote.Sites|VotingPlugin.Admin
    /av TriggerPlayerVoteEvent (Player) (SiteName) : VotingPlugin.Commands.AdminVote.TriggerPlayerVoteEvent|VotingPlugin.Admin
    /av UpdateCheck : VotingPlugin.Commands.AdminVote.UpdateCheck|VotingPlugin.Admin
    /av Users (Player) : VotingPlugin.UserEdit|VotingPlugin.Admin
    /av Users : VotingPlugin.UserEdit|VotingPlugin.Admin
    /av UUID (Player) : VotingPlugin.Commands.AdminVote.UUID|VotingPlugin.Admin
    /av Version : VotingPlugin.Commands.AdminVote.Version|VotingPlugin.Admin
    /av Vote (Player) (SiteName) : VotingPlugin.Commands.AdminVote.Vote|VotingPlugin.Admin
    /av VoteSite (SiteName) Check : VotingPlugin.Commands.AdminVote.VoteSite.Check|VotingPlugin.Admin
    /av VoteSite (SiteName) Create : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av VoteSite (SiteName) SetEnabled (True/False) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av VoteSite (SiteName) SetPriority (Number) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av VoteSite (SiteName) SetServiceSite (Text) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av VoteSite (SiteName) SetVoteDelay (Number) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /av VoteSite (SiteName) SetVoteURL (Text) : VotingPlugin.Commands.AdminVote.VoteSite.Edit|VotingPlugin.Admin
    /vote : 
    /vote Best (Player) : VotingPlugin.Commands.Vote.Best.Other|VotingPlugin.Player
    /vote Best : VotingPlugin.Commands.Vote.Best|VotingPlugin.Player
    /vote GUI (Player) : VotingPlugin.Commands.Vote.GUI.Other|VotingPlugin.Mod
    /vote GUI : VotingPlugin.Commands.Vote.GUI|VotingPlugin.Player
    /vote Help/? : VotingPlugin.Commands.Vote.Help|VotingPlugin.Player
    /vote Last (Player) : VotingPlugin.Commands.Vote.Last.Other|VotingPlugin.Mod
    /vote Last : VotingPlugin.Commands.Vote.Last|VotingPlugin.Player
    /vote Next (Player) : VotingPlugin.Commands.Vote.Next.Other|VotingPlugin.Mod
    /vote Next : VotingPlugin.Commands.Vote.Next|VotingPlugin.Player
    /vote Party : VotingPlugin.Commands.Vote.Party|VotingPlugin.Player
    /vote Points (Player) : VotingPlugin.Commands.Vote.Points.Other|VotingPlugin.Mod
    /vote Points : VotingPlugin.Commands.Vote.Points|VotingPlugin.Player
    /vote Reward (SiteName) : VotingPlugin.Commands.Vote.Reward|VotingPlugin.Player
    /vote Reward : VotingPlugin.Commands.Vote.Reward|VotingPlugin.Player
    /vote SelectChoiceReward (Reward) : VotingPlugin.SelectChoiceReward|VotingPlugin.Player
    /vote SelectChoiceReward : VotingPlugin.SelectChoiceReward|VotingPlugin.Player
    /vote SetRequestMethod (RequestMethod) : VotingPlugin.SetRequestMethod|VotingPlugin.Player
    /vote SetRequestMethod : VotingPlugin.SetRequestMethod|VotingPlugin.Player
    /vote Shop : VotingPlugin.Commands.Vote.Shop|VotingPlugin.Player
    /vote Streak (Player) : VotingPlugin.Commands.Vote.Streak.Other|VotingPlugin.Player
    /vote Streak : VotingPlugin.Commands.Vote.Streak|VotingPlugin.Player
    /vote Today (Number) : VotingPlugin.Commands.Vote.Today|VotingPlugin.Player
    /vote Today : VotingPlugin.Commands.Vote.Today|VotingPlugin.Player
    /vote Top (Number) : VotingPlugin.Commands.Vote.Top|VotingPlugin.Player
    /vote Top (Number) All : VotingPlugin.Commands.Vote.Top.All|VotingPlugin.Player
    /vote Top (Number) Daily : VotingPlugin.Commands.Vote.Top.Daily|VotingPlugin.Player
    /vote Top (Number) Monthly : VotingPlugin.Commands.Vote.Top.Monthly|VotingPlugin.Player
    /vote Top (Number) Weekly : VotingPlugin.Commands.Vote.Top.Weekly|VotingPlugin.Player
    /vote Top : VotingPlugin.Commands.Vote.Top|VotingPlugin.Player
    /vote Total (Player) : VotingPlugin.Commands.Vote.Total.Other|VotingPlugin.Mod
    /vote Total : VotingPlugin.Commands.Vote.Total|VotingPlugin.Player
    /vote Total All : VotingPlugin.Commands.Vote.Total.All|VotingPlugin.Player
    /vote URL (SiteName) : VotingPlugin.Commands.Vote.URL.VoteSite|VotingPlugin.Player
    /vote URL : VotingPlugin.Commands.Vote.URL|VotingPlugin.Player
    VotingPlugin.Admin
    VotingPlugin.Admin.Debug
    VotingPlugin.Login.RemindVotes
    VotingPlugin.Mod
    VotingPlugin.Player
    VotingPlugin.Signs.Create
    VotingPlugin.TopVoter.Ignore