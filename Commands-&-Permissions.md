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
    /av Report : VotingPlugin.Commands.AdminVote.Report|VotingPlugin.Admin
    /av Report : VotingPlugin.Report|VotingPlugin.Admin
    /av Rewards (Reward) : VotingPlugin.RewardEdit|VotingPlugin.Admin
    /av Rewards : VotingPlugin.RewardEdit|VotingPlugin.Admin
    /av SetPoints (Player) (Number) : VotingPlugin.Commands.AdminVote.SetPoints|VotingPlugin.Admin
    /av SetTotal AllTime (Player) (Number) : VotingPlugin.Commands.AdminVote.SetTotal.AllTime|VotingPlugin.Admin
    /av SetTotal Day (Player) (Number) : VotingPlugin.Commands.AdminVote.SetTotal.Day|VotingPlugin.Admin
    /av SetTotal Month (Player) (Number) : VotingPlugin.Commands.AdminVote.SetTotal.Month|VotingPlugin.Admin
    /av SetTotal Week (Player) (Number) : VotingPlugin.Commands.AdminVote.SetTotal.Week|VotingPlugin.Admin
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
    /v : 
    /v Best (Player) : VotingPlugin.Commands.Vote.Best.Other|VotingPlugin.Player
    /v Best : VotingPlugin.Commands.Vote.Best|VotingPlugin.Player
    /v GUI (Player) : VotingPlugin.Commands.Vote.GUI.Other|VotingPlugin.Mod
    /v GUI : VotingPlugin.Commands.Vote.GUI|VotingPlugin.Player
    /v Help/? : VotingPlugin.Commands.Vote.Help|VotingPlugin.Player
    /v Last (Player) : VotingPlugin.Commands.Vote.Last.Other|VotingPlugin.Mod
    /v Last : VotingPlugin.Commands.Vote.Last|VotingPlugin.Player
    /v Next (Player) : VotingPlugin.Commands.Vote.Next.Other|VotingPlugin.Mod
    /v Next : VotingPlugin.Commands.Vote.Next|VotingPlugin.Player
    /v Party : VotingPlugin.Commands.Vote.Party|VotingPlugin.Player
    /v Points (Player) : VotingPlugin.Commands.Vote.Points.Other|VotingPlugin.Mod
    /v Points : VotingPlugin.Commands.Vote.Points|VotingPlugin.Player
    /v Reward (SiteName) : VotingPlugin.Commands.Vote.Reward|VotingPlugin.Player
    /v Reward : VotingPlugin.Commands.Vote.Reward|VotingPlugin.Player
    /v SelectChoiceReward (Reward) : VotingPlugin.SelectChoiceReward|VotingPlugin.Player
    /v SelectChoiceReward : VotingPlugin.SelectChoiceReward|VotingPlugin.Player
    /v SetRequestMethod (RequestMethod) : VotingPlugin.SetRequestMethod|VotingPlugin.Player
    /v SetRequestMethod : VotingPlugin.SetRequestMethod|VotingPlugin.Player
    /v Shop : VotingPlugin.Commands.Vote.Shop|VotingPlugin.Player
    /v Streak (Player) : VotingPlugin.Commands.Vote.Streak.Other|VotingPlugin.Player
    /v Streak : VotingPlugin.Commands.Vote.Streak|VotingPlugin.Player
    /v Today (Number) : VotingPlugin.Commands.Vote.Today|VotingPlugin.Player
    /v Today : VotingPlugin.Commands.Vote.Today|VotingPlugin.Player
    /v Top (Number) : VotingPlugin.Commands.Vote.Top|VotingPlugin.Player
    /v Top (Number) All : VotingPlugin.Commands.Vote.Top.All|VotingPlugin.Player
    /v Top (Number) Daily : VotingPlugin.Commands.Vote.Top.Daily|VotingPlugin.Player
    /v Top (Number) Monthly : VotingPlugin.Commands.Vote.Top.Monthly|VotingPlugin.Player
    /v Top (Number) Weekly : VotingPlugin.Commands.Vote.Top.Weekly|VotingPlugin.Player
    /v Top : VotingPlugin.Commands.Vote.Top|VotingPlugin.Player
    /v Total (Player) : VotingPlugin.Commands.Vote.Total.Other|VotingPlugin.Mod
    /v Total : VotingPlugin.Commands.Vote.Total|VotingPlugin.Player
    /v Total All : VotingPlugin.Commands.Vote.Total.All|VotingPlugin.Player
    /v URL (SiteName) : VotingPlugin.Commands.Vote.URL.VoteSite|VotingPlugin.Player
    /v URL : VotingPlugin.Commands.Vote.URL|VotingPlugin.Player
    VotingPlugin.Admin
    VotingPlugin.Admin.Debug
    VotingPlugin.Login.RemindVotes
    VotingPlugin.Mod
    VotingPlugin.Player
    VotingPlugin.Signs.Create
    VotingPlugin.TopVoter.Ignore