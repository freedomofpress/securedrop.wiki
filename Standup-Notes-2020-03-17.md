Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Mickael, Nina, Ro
 
# Topics and Call-outs

- FYI: Skipping sprint planning until workstation release is done, continuing in Kanban mode for now
- support sync is on today
- Jen: will sign on around 2pm Eastern after my thing, at that point will continue to make changes to any of my PRs, else will assist in review. Let's delay client sync a couple hours if that still works for folks

- Conor/Mickael to coordinate on testing Qubes upstream fix for updates

# Allie
 
*Yesterday:*
- Reviewed/merged John's star/toggle fix
- Looked at Jen's PR for fixing JI/client sync issues
- Did some testing with JI + client
- Worked on PR for deletion crasher (release blocker)

*Today:*
- https://github.com/freedomofpress/securedrop-client/pull/942 (snippet/deletion fixes)
- maybe https://github.com/freedomofpress/securedrop-client/pull/944 (blocked UI)
 
*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*
- Small monitoring updates for SD 1.2.2 release
 
*Today:*
- Prod install on QA hardware
- Confirm https://github.com/freedomofpress/securedrop-workstation/issues/491 is closed
- Confirm https://github.com/freedomofpress/securedrop-workstation/issues/492 is closed
- Test https://github.com/freedomofpress/securedrop-workstation/issues/485 ? (requires testing repos in prod install)

*Blockers or Asks:*
- Mickael, let's chat async about SDW 485
 
# Erik
 
*Yesterday:*
- 1.2.2 release messaging
- Research planning w/ Nina & Martin
- Pilot org follow-up re: remote provisioning

*Today:*
- Back to QA, docs
 
*Blockers or Asks:*
Pls join cross-team support sync at 10:30 AM PDT / 1:30 PM EDT

# Jen
 
(see above)

# John
 
*Yesterday:*
- Client work
 
*Today:*
- Sync w/ Allie on client prioritizaiton
 
*Blockers or Asks:*
None
 
# Kev
 
*Yesterday:*
- 1.2.2
 
*Today:*
- Remote SVS advisory
- 1.2.2 follow-up (backport)
- Workstation QA

*Blockers or Asks:*
- Blocked on upgrade boxes - no docs. Mickael will coordinate with Kev.
 
# Kushal
 
*Today:*
 * reviewed https://github.com/freedomofpress/securedrop-client/pull/937
 * commented https://github.com/freedomofpress/securedrop-client/pull/870
 * Dig through client functional testing https://github.com/freedomofpress/securedrop-client/pull/788
 * Meeting with Ntoll on the above ^^
 * Took some time, but managed to test against latest whonix test template rpms https://github.com/freedomofpress/securedrop-workstation/issues/491
 
*Tomorrow:*
 
*Blockers or Asks:*
 - none
# Mickael
 
*Yesterday:*
- 1.2.2

*Today:*
- Workstation QA (MIME type handling, link handling in client)
- Upgrade boxes
    
*Blockers or Asks:*
None

# Nicholas
* Today:
  - Attempted (and failed) to squash/rebase #780 (blocked UI) with master. This was a very frustrating and fiddly mess which, despite squashing my commits, ended up with all sorts of failing tests and complicated merge conflicts. In the end I started from current master and "manually" copied over the changes I'd made in #780 into a new branch, re-tested (with 1000 sources) and updated the test suite as appropriate. I've closed #780 and created PR #944 to replace it. Please especially check the source deletion behaviour because I'm nervous I may have missed something since the way sources are deleted on an update is changed quite a bit. This all took around 5 hours of careful code massaging.
  - Updating #950 (active state on FramelessDialogs) to match UI specification and behaviour.

* Blockers / Asks
  - None
  - Will fix up functional tests tomorrow unless otherwise directed, then onto remaining UI polish issues.
 
# Nina
 
*Yesterday:*
- P/t day, reviewed intake survey w/ Erik and Martin
- 1:1 w/ Ro
*Today:*
- Import survey into Wagtail
- Update pilot research plan
    
*Blockers or Asks:*
None
 
# Ro
 
*Yesterday:*
- Comms and support catch-up and a few misc support tasks- glad to be back!
- fast reviews of Erik's docs PRs 
- working on draft SecureDrop WFH document
- Pilot user research meeting with Nina (thanks for recos!)

*Today:*
- meetings re last week's on-site
- meetings re rest of staff stuff
- reviewed Martin's WFH blog post skeleton
- add to SecureDrop WFH document 
- misc support
- prepare quote for remote DST/consulting
    
*Blockers or Asks:*
- none, but it's likely that post-on-site tasks will be 20-30% of my time spread out over the next week to 2 weeks        
      