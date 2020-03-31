Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

Check-in on
- #1007 Timeout issue

- https://github.com/freedomofpress/securedrop-client/pull/975 - duplicate API jobs

Needed releases today

- proxy to fix timeout handling 
  - Allie will review change
  - Mickael / Jen point for release

- client to fix tooltip inflation & source list ordering
  - Mickael / Jen point for release

- workstation to fix libxenlight issue
  - Mickael reviewing change
  - Conor will prepare prod release / Kev will review

QA responsibilities
- Erik will test gnome-disk-tool addition now
- QA responsibilities later today: Kev, Erik, Ro

- nightly build issue (fixed)
  - Whenever we update changelog in packaging repo without corresponding tag, will cause builds to fail.
  - see historical discussion in https://github.com/freedomofpress/securedrop-workstation/pull/515
  - maintainer docs updated in https://github.com/freedomofpress/securedrop-debian-packaging/pull/160

# Allie
 
*Yesterday:*
 - Reviewed two prs: (1) reverting a tooltip change, and (2) reordering source widgets by last_updated
 - John repro'd my issue: https://github.com/freedomofpress/securedrop-client/issues/1007 and we learned that the timeout value passed from the client is not used by the proxy
 - Did lots of scalability testing: https://github.com/freedomofpress/securedrop-client/issues/1007#issuecomment-605376403

*Today:*
 - Review and test a fix for https://github.com/freedomofpress/securedrop-client/issues/1007
 - Ready to help with anything else around release blockers and the release

*Blockers or Asks:*
 - None

# Conor
 
*Yesterday:*
- Debugging vm-failed-to-start behavior with Erik, opened https://github.com/freedomofpress/securedrop-workstation/pull/516
- Reviewed and merged https://github.com/freedomofpress/securedrop-workstation/pull/515 (broke builds)
 
*Today:*
- Releasing prod RPM after merge of SDW 516
 
*Blockers or Asks:*
- Mickael: recap merge order for packaging (DONE, see changes in https://github.com/freedomofpress/securedrop-debian-packaging/pull/160)
 
# Erik
 
*Yesterday:*
(Friday)
- Docs review. Install docs (thanks Kev) and screenshots (thanks Ro) are now live.
- Heavy testing on libxenlight issue, looks like https://github.com/freedomofpress/securedrop-workstation/pull/516 may resolve or mitigate
 
*Today:*
- QA
- Final docs changes as needed
- Send out survey, other pilot comms
 
*Blockers or Asks:*
Survey review
 
# Jen
 
*Yesterday:*
(PTO)
 
*Today:*
- Release-related reviews, getting releases out
- Testing with many sources

*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- scaling issues (#1007)
- fixing tooltip spam
 
*Today:*

- rebuilding staging environment after qubes damage
- hopefully resolving #1007, scalability
 
*Blockers or Asks:*

- None
 
# Kev
 
*Yesterday:*
 
*Today:*
- securedrop-export release
- Checklist for pre-install and post-install tasks
- QA

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
- CI was giving us misleading information re: proxy/SDK behavior, opening up multiple related issues
 
*Tomorrow:*
 
*Blockers or Asks:*
 
# Mickael
 
*Yesterday:*
- gnome-disks to sd-devices (released, thanks kev and conor for reviews)
- opened docs update in https://github.com/freedomofpress/securedrop-debian-packaging/pull/160 
*Today:*
https://github.com/freedomofpress/securedrop-workstation/pull/516 : can't reproduce the underlying issue
- help with release(s) as needed
    
*Blockers or Asks:*
None
 
# Nina
 
*Yesterday:*
 
*Today:*
    
*Blockers or Asks:*
 
# Ro
 
*Today:*
- Support comms/clean up old Redmine queries as I go
- DST standup
- QA as needed
- possible learning time
   
*Blockers or Asks:*
NOne