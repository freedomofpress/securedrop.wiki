Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Ro
 
# Topics and Call-outs

## SecureDrop 1.6.0
- We've completed two QA runs (VMs, cron-apt update, NUCs and Mac Mini)
- One new issue opened for Journalist Interface reply handling: https://github.com/freedomofpress/securedrop/issues/5543 - not a regression but relatively small, Kev will attempt fix during QA period.
- Pre-release messaging going out today by end-of-day
- Kushal will potentially do clean VM install tomorrow

## Next steps for SecureDrop Client DB migration
- Allie will copy Alembic upgrade testing logic from SecureDrop into SecureDrop Client as part of fixing https://github.com/freedomofpress/securedrop-client/issues/1149

## Allie maintainership nomination!
https://forum.securedrop.org/t/adding-allie-as-new-maintainer/1368

# Allie
 
*Yesterday:*
- Fixed up three open client PRs as feedback from reviews came in
- Created a data migration to address the journalist_id issue: https://github.com/freedomofpress/securedrop-client/issues/1149 and started work on writing test infra code to test migration upgrade and downgrade scenarios

*Today:*
- Starting on SDK changes to support /users and seen/unseen
- Continue work on adding test code to test alembic migration upgrade and downgrade scenarios
- Standing by to help with template consolidation if needed

(After discussion - may prioritize template consolidation changes)

*Blockers or Asks:*
- None

# Conor
 
*Yesterday:*
- Submitted quick-fix for CI problem https://github.com/freedomofpress/securedrop/issues/5540, already merged
- Early log out
 
*Today:*
- Check on Weblate
- Quick look at securedrop-docs CI being stuck, e.g. https://github.com/freedomofpress/securedrop-docs/pull/9
- Revisit template consolidation, specifically updater story
 
*Blockers or Asks:*
- Re kernel testing for hardware support, let's order more devices to parallelize identifying supported hardware?
 
# Erik
 
*Yesterday:*
- Sprint prep w/ Mickael
- First round review of Joan's docs PRs
- Functional testing of reply badges PR
- Wrote up notes on sd-log issue: https://github.com/freedomofpress/securedrop-workstation/issues/583

*Today:*
- A bit of final exploratory testing ^^
- Help with pre-release messaging as needed
- Finish up sprint prep for tomorrow
- Technical work as time allows: sd-log, small template consolidation tasks
 
*Blockers or Asks:*
Conor: Would be good to chat a bit about #583 before I attempt resolution
  - Conor: Sure, afternoon pretty open today, let's chat

# Joan
 
- Docs PR updated
- Working on issue selection for Hacktoberfest
- Other docs issues 

*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- NUC7 QA (SRBDS was OK)
 
*Today:*

- Finishing QA
- Focal staging
- Focal GPG error

*Blockers or Asks:*
None

# Kev
 
*Yesterday:*
- QA, finished VM update scenario

*Today:*
- Will address bug in JI with missing replies
- Picking up template consolidation tasks

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Was sick last two days
* Started reviewing https://github.com/freedomofpress/securedrop-client/pull/1147
* https://github.com/freedomofpress/securedrop/issues/5499
  - updated with diff which can solve keyring issue 
* Started working on #5524 
  - created draft PR https://github.com/freedomofpress/securedrop/pull/5544


*Tomorrow:*
- QA and other work
 
*Blockers or Asks:*
- Can someone please paste me the steps for clean install

# Mickael
 
*Yesterday:*
- QA
- Started looking at https://github.com/freedomofpress/securedrop-client/issues/1150 (almost done)

*Today:*
- Final review of  https://github.com/freedomofpress/securedrop-client/issues/1150
- look into https://github.com/freedomofpress/securedrop-client/issues/1141
- schedule deletion discussion
*Blockers or Asks:*
None

# Ro
 
- NUC8 testing: see issue 5304. Thanks Mickael for pairing with me this am. Have some new steps to try and some followup support offered from Conor. Also, at k-ev’s discretion, if these steps i’m trying now fail, willing to drive the server to TO today
- Will also have a kernel for kev we can try on the NUC10s to see if resolves ethernet/NIC issues (?)
- General hw: also compiling list of NUC alternatives, will discuss in support sync. Reccos welcome.
- pre-release comms: should be ready to go.