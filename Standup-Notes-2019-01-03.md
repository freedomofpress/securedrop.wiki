Participants (alphabetical): Conor, Heartsucker, Jen, Kevin, Kushal, Mike, Mickael

# Conor

*Yesterday*: Checking out xenial iptables apt upgrade, pushed up a fix that should resolve, pinged kushal for review
 
*Today*: Reviewing today mickaels' cron-apt logic reshuffle. Vagrant boxes for update scenario needs update. 

# Heartsucker

*Yesterday:* Finished up unit testing for the securedrop PR
 
*Today:* Found a potential bug
    
*Blockers:* Chat between Jen and Heartsucker re: client, Kushal review on static config

# Kevin

*Yesterday:* Support fun handling the upgrade situation

*Today:* Xenial PRs, cron-apt

*Blockers:* None

# Kushal
 
*Yesterday:* Testing Conor PR
 
*Today:* Why noninteractive do-release-upgrade
 
*Blockers:* None
 
# Mike
 
*Yesterday:* Bumped support portal redmine version for securiteh fixes upstream
 
*Today:* In the process of bumping discourse right now (site is currently down)... looks like our calendar plugin is breaking the upgrade process. Will have to disable that temporarilily.
    
*Blockers:* none.
 
# Mickael
 
*Yesterday:*

- reviewed and merged packaging #32 (reproducible builds)
- #4003 (cron-apt) #3962 (apparmor update for xenial) and #2726 (kernels) need review
- Commented on #3963 (pam common auth in xenial)

*Today:*

- Review PRs /support as needed
    
*Blockers:*

Kernel PR needs to get reviewed

# Jen

* Yesterday*: Reviewed couple PRs in securedrop-client, one over in securedrop, reduced flaking in functional test PR a bit, had a couple questions which I dropped in the ticket

*Today*: Got answers to my q's from Kushal, updating that PR and then approving for merge. Then digging into why Tor Browser 8 is sad when used with Selenium 

# Extended discussion

Code owners: speak or forever hold your peace:https://github.com/freedomofpress/securedrop/pull/4012

Apache config - https://github.com/freedomofpress/securedrop/issues/3977

noninteractive upgrades discussion

Run through PRs: https://github.com/freedomofpress/securedrop/pulls

Cloudflare discussion? Used on securedrop.org, weblate (privacy), forum. not support and not apt