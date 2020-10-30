Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Ro
 
# Topics and Call-outs

## SecureDrop Workstation 0.5.0 Release and QA

Tracking issue: https://github.com/freedomofpress/securedrop-workstation/issues/624

QA matrix: https://docs.google.com/spreadsheets/d/1yrppdSQ8mQS6kW9ZnZI_h9A2_haMjzAPKOSYhgAby6M/edit#gid=1369125213

Test plan: https://github.com/freedomofpress/securedrop-workstation/wiki/0.5.0-Test-Plan

Kev will handle remaining changelog updates

## Release/versioning strategy for SD Client

(Allie) Perhaps we can start releasing the SecureDrop Client more like we're releasing SD Core, e.g., with release candidates and release branches. As far as versioning, the journalist badges are a new feature we don't have in the JI (journalists will be able to see who sent a reply), which may deserve a minor bump. 

(Kushal) +1 to minor bump

(Erik) Will put in small PR to bump it to 0.3.0

## SQLAlchemy errors on Focal

https://github.com/freedomofpress/securedrop/issues/5605

# Allie
 
*Yesterday:*
* https://github.com/freedomofpress/securedrop-client/pull/1172 (requirements updatetouse sdk 0.2.0) ready for review
* finished functional tests for seen feature
* worked on client tests and cassettes to encorporate sdk changes

*Today:*
* QA for template consolidation
* https://github.com/freedomofpress/securedrop-client/pull/1164 (add-seen-tables) will be ready, but let's wait until 1172 is merged <- Mickael will take a look
* work on unit tests for seen feature

*Blockers or Asks:*
- None

# Conor
 
*Yesterday:*

- Non-SD
 
*Today:*
- Happy path testing scenarios from the QA matrix
 
*Blockers or Asks:*
- None
 
# Erik
 
*Yesterday:*
- Sprint planning and associated follow-up
- Added changelog for next client version, forced nightly build and then diabled nightlies for client via https://github.com/freedomofpress/securedrop-debian-packaging/pull/205
- UXFund proposal work
- SD Support

*Today:*
- SecureDrop Workstation QA
- Progress report to the BASICS folks
- Finishing touches on UXFund proposal
 
*Blockers or Asks:*
None

# John
 
*Yesterday:*
 
*Today:*
- Sprint tasks, investigating Focal issue

*Blockers or Asks:*
None

# Kev
 
*Yesterday:*
NUC8 docs PR is ready for review

*Today:*
- Release planning
- Changelog updates
- Safe deletion
- Sprint tasks

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Rebased and updated #5544
 * Worked to find a solution for https://github.com/freedomofpress/securedrop/issues/5605

*Tomorrow:*
 * Holiday

*Blockers or Asks:*
* None

# Mickael
 
*Yesterday:*
- SDK release

*Today:*
- Mtgs, QA

*Blockers or Asks:*
None

# Ro
 
*Yesterday:*
- meetings/sprint planning
- little time on David's Qubes/VPN setup
- v3 backup/restore: may have made things overcomplicated
- prep for today's DST meeting

*Today:*
- DST comms + meeting
- simpler v3 restore documentation (restore given same existing server config)
- Invoicing sync w Ryan
- Sync w/ Olivia if time
- Review Kev's NUC8 setup docs

*Blockers or Asks:*
- none