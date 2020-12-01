 
Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

## Bugcrowd triage this week
- John taking care of it this week
## Kanban reminder
- We're now off-sprint until the new year
- "Next up" column has unfinished tickets from last sprint, plus some new high priority ones
- Please self-assign more judiciously to avoid toe-stepping
- Please help keep "Ready for review" at manageable length

## Ro part-time reminder
- ~20-30 hours/week
- Reduced attendance at standup, sprint planning etc.

## Focal Update (it was DNS)
- DNS resolving not working in staging environment
- Focal uses systemd-resolved; doesn't work with our current configuration
- Recommendation from folks Kushal spoke to is to disable systemd-resolved and switch back to /etc/resolv.conf type configuration
- OSSEC https://github.com/freedomofpress/securedrop/pull/5638
- (Mickael) Some errors may be related to systemd transition as well (service does not start).
- (Kushal) I observed same failure mode in Xenial, but then it restarts.

# Allie
 
*Yesterday:*
(Holiday, recap: seen/unseen merged, reviewed loaddata pr)

*Today:*
- Help with review
- To help with UX reviews, update script to initialize dev server with more demoable data

*Blockers or Asks:*
None

# Conor
 
*Yesterday:*
- Holiday break =)
 
*Today:*
- Updating those SD CI boxes - https://github.com/freedomofpress/securedrop/issues/5642

 
*Blockers or Asks:*
None
 
# Erik
 
*Today:*
- Report for BASICS program
- Backlog grooming; may get back to SDK pytest refactor if time permits

*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- PTO/holiday
 
*Today:*

- #5645 (data loading chaos or order)
- Catching up on reviews
 
*Blockers or Asks:*

- If you have opinions on test database randomness or predictability, drop by #5645
 
# Kev
 
*Yesterday:*
- reviewed and appended to Conor's f32 securedrop-workstation docs PR 
- fixed codecov reporting - our coverage version was producing a bunch of misses for non-existent lines, update fixed.
 
*Today:*
- comms catchup
- reviewed/merged community core PR adding a root check to securedrop-admin.
- meeting re: part-time transition with Ro
- working on Qubes provisioning for FPF laptops.
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Time spent in the Focal land fighting with DNS and OSSEC
 -  https://github.com/freedomofpress/securedrop/pull/5638
*Tomorrow:*
 * Picking up where I left
*Blockers or Asks
 * None

# Mickael
 
*Yesterday:*
- Focal review (5639): 
  - DNS resolver change
  - Ossec upstrem patch fix for dns
  - opened infra ticket to pin vagrant boxes: the apparmor error was due to apparmor error at box build-time
- Reviewed/merged 5654 ( multiple ssh keys)

- reviewed client pr 1192
- reviewed coverage (#5657) - coverage is now at the correct ~85%; much lower reports were due to old version

*Today:*
 - Address ci docs PR
 - Look into ossec service issues (init vs systemd issues)
*Blockers or Asks:*
 
# Nina

- UxR follow-up (two interviews this week)
 
# Ro
 
*Yesterday:*
- Support comms, f32 migration of templates
- Additional documentation for responding to requests from journalists

*Today:*
- Meetings/part-time transition planning
- Workstation pilot org checkins/followup

*Blockers or Asks:*
- none    