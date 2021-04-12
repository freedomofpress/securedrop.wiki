 
Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Nina, Ro

# Topics and Call-outs

## 1.8.1 

Release issue: https://github.com/freedomofpress/securedrop/issues/5891

QA matrix: https://docs.google.com/spreadsheets/d/1JZZ6kozgfFSkMV2XWjajWoLDmABjnzUsmbMCOhUaAAg/edit#gid=373736950

Changes in https://github.com/freedomofpress/securedrop/pull/5894 are Ansible-only, proposal is to not cut an RC2 and test with these changes applied locally on the Admin Workstation

- One more round of testing against an RC1 server requested during next QA step-through


* https://github.com/freedomofpress/securedrop/issues/5835 someone should test this on hardware on Focal

- Mickael will be testing on Mac Minis today, including fwdupd issue

- Kev will likely do NUC8/NUC10 today

# Allie
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Conor
 
*Yesterday:*
- learning time
 
*Today:*
- Investigating wheel build variation in https://github.com/freedomofpress/securedrop-debian-packaging/issues/241#issuecomment-816221094
 
*Blockers or Asks:*
- Kushal, after release, curious on your thoughts for  https://github.com/freedomofpress/securedrop-debian-packaging/issues/241#issuecomment-816221094
 
# Erik
 
*Yesterday:*
(Friday)
- CoC updates
- Started running PR for wordlist updates: https://github.com/freedomofpress/securedrop/pull/5895 (not for 1.8.1) - as you notice potentially offensive codenames/designations, you can add to the branch
- Reviewed Qubes updater behavior during learning time
 
*Today:*
- Backlog grooming, focusing on near-term backlogs ahead of next sprint
- Support comms & coordination
- Review Gonzalo's docs PRs
- Back to updater logging work as time permits

*Blockers or Asks:*
None
 
# John
 
*Yesterday:*
 
*Today:*
- Prep for translator meeting
 
*Blockers or Asks:*
- Review on presentation appreciated ^
 
# Kev
 
*Yesterday:*
- Fix for #5894
 
*Today:*
- HTTPSE onion name changes
- QA against 1.8.1
- Support for ongoing Focal migrations
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
- ✅ Release management date:2021-04-14 https://github.com/freedomofpress/securedrop/issues/5891
 - More QA on the same, updated the issue.
- ✅ https://github.com/freedomofpress/securedrop-docs/pull/199 
*Tomorrow:*
 * As required
 - 🔲 Started digging into https://github.com/freedomofpress/securedrop-debian-packaging/issues/241
*Blockers or Asks:*
 * None
# Mickael
 
*Yesterday:*
- PTO

*Today:*
- 1.8.1 QA
- review some packaging changes
- review ossec docs https://github.com/freedomofpress/securedrop-docs/pull/199

*Blockers or Asks:*
 
# Nina
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Ro
  
*Today:*
- migration support
- some firewall tasks (pfsense 2.5.0) and hardware tasks for an instance
- meetings + outreach re: migration
- onion names + icinga updates

*Blockers or Asks:*
- ask/callout: It will be ideal if I can update Icinga instance pretty regularly for the next couple weeks, and I understand that there is an upstream icinga issue in infra that is blocking icinga PRs. No urgent problem right now, but hopefully something that can be resolved this week.
    