
Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Ro
 
# Topics and Call-outs

## 1.6.0 closeout
- Backport PR: https://github.com/freedomofpress/securedrop/pull/5565 - Kev will review
- Upgrade testing boxes (Mickael, in future maybe Allie)

## Tech mtg
- Chat more about deleted users & IDs

Deletion issue: https://github.com/freedomofpress/securedrop/pull/5565
- Potentially discuss at tech mtg

# Allie
 
*Yesterday:*
- started on adding support for seen feature in sdk and client

*Today:*
- continue to work on seen feature in sdk and client 
- review https://github.com/freedomofpress/securedrop-sdk/pull/133
- initial review on draft pr https://github.com/freedomofpress/securedrop-sdk/pull/134
- review https://github.com/freedomofpress/securedrop-sdk/pull/136

*Blockers or Asks:*
None

# Conor
 
*Yesterday:*
- Template consolidation, opened draft PR of salt changes https://github.com/freedomofpress/securedrop-workstation/pull/619
 
*Today:*
- Reviewing sd-log hostname changes for whonix https://github.com/freedomofpress/securedrop-log/pull/18
- Writing test plan for template consolidation work
 
*Blockers or Asks:*
- Infodump on template-consolidation progress tomorrow at 9AM PT / 12PM ET, open to all
 
# Erik
 
*Yesterday:*
- Help w/ 1.6.0
- SDK PR for `/users` endpoint, still needs qrxexec tests
  - Submitted fix for setUp logic when TOTP token fails
  - Submitted fix for test that broke due to changes in 1.6.0

*Today:*
- SDK follow-up
- Maybe poke at dead code findings
- UXFund discussion w/ Nina & Louise
- Help with other open PRs as needed, some issue/backlog curation
 
*Blockers or Asks:*
None

# John
 
*Yesterday:*
- QA for release
- Investigate  issue with translator credits
- Erin mentioned issue where we're not properly pluralizing

*Today:*
- Learning time
- Maybe poke at sd-proxy

*Blockers or Asks:*

# Kev
 
*Yesterday:*
- Release-related tasks
- Figure out how to update dependencies

*Today:*
- Redoing securedrop-debian-packaging PR
- Switch over to PR review for template consolidation
- Close out release via backport PR

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Commented on https://github.com/freedomofpress/securedrop-workstation/pull/618/ with my notes from that time.
 *  #5544 pushed more package updates, pytest is happily failing in one case via testinfra 
   - example: https://app.circleci.com/pipelines/github/freedomofpress/securedrop/1133/workflows/556ab459-6515-4104-a338-7eb3355bd314/jobs/45446
   - if I update testinra, the world will break and I will have to cry.
   - ^^ may be this is the way

*Tomorrow:*
* 5544 and related testinfra + reviews as required

*Blockers or Asks:*
* none

# Mickael
 
*Yesterday:*
- release
- wheel/dependency updates
- safe deletion kickoff prep
- badge pr review (currently working though functional test plan)
- updated template consolidation threat model docs with package list
*Today:*
- upgrade boxes / close out release tasks
- safe deletion kickoff at 3PM EST today
- more review of badge pr
- more review of wheel/dependency updates
- Read up on template consolidation 
*Blockers or Asks:*
- none

# Ro
 
*Yesterday:*
- Meeting scheduling, support comms
- Release comms (congrats everyone!)
- Reviewed a few small sd-workstation-docs PRs

*Today:*
- Redmine reunion
- Support comms followup task from yesterday
- Review meeting + feedback on filmmaker security guide for DST
- leftover sprint tasks

*Blockers or Asks:*
- Note: we received our speaker slot (Ro/Conor) for an upcoming SD Workstation demo, see calendar