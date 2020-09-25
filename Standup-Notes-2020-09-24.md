Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Ro
 
# Topics and Call-outs

## 1.6.0 check-in
- Thanks to all for pushing over API changes. Cut the RC1 branch. Changelog has been pushed to the branch and branch protections are enabled. Release ticket has been updated to include test plan and test matrix. Debs PR is ready for review that includes the RC1 Debs.
- Kev reviewed a string change, Kushal will import into Weblate later.
- Kev, John, Allie will review test plan and QA matrix.
- Kev will review/merge RC1 packages
- John will poke more at demo and aim to announce by end-of-day.

## Hacktoberfest
- Yes, let's participate (small scale, probably SD Core and Client)
- Joan and Erik will coordinate

## Roadmap recap


# Allie
 
*Yesterday:*
- Seen/unseen PRs
- Reply badges

*Today:*
- Reply badges
- User auth

*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*
- Review of 1.6 seen/unseen PRs
- Updating docs repo settings for securedrop-docs
 
*Today:*
- Re-review of demo site when ready (TOTP helper still to land)
 
*Blockers or Asks:*
- Mickael: Pair today for 10m to review securedrop-docs settings?
- Kushal: Any required LM duties for today? 
 
# Erik
 
*Yesterday:*
- Finished up docs removal / tooling changes PR: https://github.com/freedomofpress/securedrop/pull/5520

*Today:*
- Update release docs per standalone docs repo migration, other docs updates
- Attending Kev's SecureDrop talk :) !!
 
*Blockers or Asks:*
- Docs cutover, review on #5520 above

# Joan
 
*Yesterday:*
- Mickael/Erik chat to go over comms apps, working on PR for contributor guide
 
*Today:*
- Continue ^^

*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- seen/unseen
 
*Today:*

- demo
- 1.6.0 test plan

*Blockers or Asks:*

- None

# Kev
 
*Yesterday:*
- Talk script
- Helped shepherd #5505

*Today:*
- Reviewed and approved Kushal's dependency PR for Focal
- Merged and backported small string change
- SD talk
- Review test plan for 1.6.0

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * While looking at testinfra on Focal, filed https://github.com/freedomofpress/securedrop/pull/5527 to fix #5522, no typing module dependency on Python 3.8 (Focal)
 * Million times running the testinfra to find issues
 * Will file a PR (in some time, last set of tests running) for more testinfra fixes

*Tomorrow:*
 * QA train + other work

*Blockers or Asks:*
* None

# Mickael
 
*Yesterday:*
- RM tasks:
    - Changelog
    - Test plan
    - Test matrix
    - RC1 debs PR are up

*Today:*
- More rm tasks, QA
- Help docs cutover

*Blockers or Asks:*
None

# Ro
 
*Yesterday:*
- NUC8 hardware testing: see partial update in https://github.com/freedomofpress/securedrop/issues/5304 -> Conor can help with kernel fun
- misc support correspondence
- kev's presentation

*Today:*
- support meeting (thanks mickael!), 1:1 with olivia
- hardware acquisition meeting later today for new SD instance
- nuc8 cont'd
- docs tasks
- kev's talk <3
- 1:1 with erik later

*Blockers or Asks:*
- ask: If someone has time to talk me through some further kernel/initramfs debugging steps, would be much appreciated
- ask: have not started 1.6.0 pre-release comms, will be starting this later today or on Monday
- note: I'm recommending hardware for 2 new instances today. Sanity-checking re: available hardware in Wire support