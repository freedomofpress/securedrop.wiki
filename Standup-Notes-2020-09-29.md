Participants (alphabetical): Allie (async), Conor, Erik, John, Kevin, Mickael, Ro
 
# Topics and Call-outs

## SecureDrop 1.6.0
- Thanks to Kevin, John & others who have helped to improve test plan.
- (Mickael) One round of QA, no problems except for lingering .pyc files.
  - (John) Updated test plan to clarify when .pyc files are expected
- (Kev) Added extra row for SRBDS testing. Do we need kernel fix?
- (Mickael) Will investigate / open a ticket. It's a microcode mitigation.
- Pre-release messaging available for review (see Slack)
- John will do NUC7 cron-apt update testing today, Kev will finish up his round

## CI flakes
- Conor will poke at deb-tests-focal timeout settings

## Support Sync
- Cancelled today (no need)

## Template consolidation

## docs.securedrop.org switchover
- Switchover complete, final docs changes pending

## docs simplification - keep or dump shared directory bit in Tails VM setup?
- (Mickael) Never used this setup, never worked for me
- (Conor) Would advocate for removing
- (Kev) Will file issues

# Allie
 
*Yesterday:*

* found a bug where we weren't styling replies that failed to decrypt correctly and fixed it here: https://github.com/freedomofpress/securedrop-client/pull/1151 - now ready for review
* finished work on https://github.com/freedomofpress/securedrop-client/pull/1142 - it is now ready for review and should only need a rebase once #1147 is in and if we want to switch out the user icon for a different temporary deleted-user icon (the hard part is done that sets the pixmap instead of user intials for when the user is deleted so now we can just swap out the image)
  - follow up PR will show full name in a hover over the badges and we'll have to come up with text we want to show for the "deleted" user

*Today:*

* https://github.com/freedomofpress/securedrop-client/pull/1147 just needs the alembic data migration (uuids -> ids in the replies table)  and will soon be ready
* update sdk to support /users endpoint and update client to fix https://github.com/freedomofpress/securedrop-client/issues/1143#issuecomment-690714597
* update sdk to support /seen endpoints and to provide full reply and submission details to the client
* respond to any PR reviews if needed
* if there's time, work on ongoing refactor to simplify how we manage user auth

*Blockers or Asks:*
 
# Conor
 
*Yesterday:*
- Made docs.securedrop.org final, now using "securedrop-docs" repo
- Grant review for SD
- Conferred with Ro on 5.4.x kernel build for NUC10 compat
 
*Today:*
- Monitoring weblate activity (did not do yesterday)
- Timeboxed look at https://github.com/freedomofpress/securedrop/issues/5540
 
*Blockers or Asks:*
- Mickael: Another look at latest SD grant would be great, due tomorrow
 
# Erik
 
*Yesterday:*
- Reviewed Allie's fix for styling issue in client
- Started on spike for https://github.com/freedomofpress/securedrop-workstation/issues/583
- Finishing touches on docs migration
- Took spin through 1.6.0 messaging
- Sprint prep

*Today:*
- Review Joan's docs PRs
- Hacktoberfest issues review
- More sprint prep
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- test plan review
- type annotation PR review
 
*Today:*

- NUC QA
- Focal staging on qubes, to enable...
- Focal GPG error investigation

*Blockers or Asks:*

- None

# Kev
 
*Yesterday:*
- QA against VMs

*Today:*
- ^^
- Docs PR review
- Hardware discussion w/ Ro
- Pick up work on template consolidation

*Blockers or Asks:*
None
 
# Kushal
 
Time off

# Mickael
 
*Yesterday:*
- QA and release tasks
- Review fundraising proposal
- started review of https://github.com/freedomofpress/securedrop-https-everywhere-ruleset/pull/12/files
- Quick spin through hacktoberfest list
*Today:*
- Finish QA (rc1 apt upgrade on mac mini scenario)
- More review of https://github.com/freedomofpress/securedrop-https-everywhere-ruleset/pull/12/files
- More review of fundraising proposal
- Review https://github.com/freedomofpress/securedrop-client/pull/1151
- Meetings

*Blockers or Asks:*
- None

# Ro
 
*Yesterday:*
- Pre-release comms (thanks everyone!)
- NUC8 testing (thanks conor!)--still a problem
- Meetings
- Support correspondence with prospective SD orgs
- Responded to DST audit followup from client

*Today:*
- Support portal cleanup + correspondence
- DST correspondence
- Added an org to STN staging
- https://github.com/freedomofpress/securethenews/issues/274
- NUC8 hardware compat testing continued--see https://github.com/freedomofpress/securedrop/issues/5304 for updates as I have 'em
- 1:1 with Kev later to try to troubleshoot ^
- review Erik's redmine docs

*Blockers or Asks:*
None

