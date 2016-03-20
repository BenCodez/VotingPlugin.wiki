#### VoteSites are how my plugin knows what to do when a vote is received

# Adding a VoteSite
`VoteSites:
  # SiteName (Can be anything, just don't have 2 the same name)
  PMC:
    # The serviceName from the vote, has to be correct to work correctly
    Site: 'Site from above'
    # vote url for /vote, direct link to vote
    VoteURL: 'link to vote URL here, used in /vote'
    # Time between votes in hours (used for /vote next and reminder msg on login)
    votedelay: 24`