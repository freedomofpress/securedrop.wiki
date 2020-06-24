
Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

- QA: aiming to test w/ NUC8+NUC10, maybe phase out NUC5 and Mac Mini soon

    - At minimum, by SD 2.0.0, we'll stop supporting NUC5 and Mac Mini


- Reminder: FPF has a WFH budget for remote workers, please talk to Ryan if you need help making your setup more useful

- Cross-team knowledge share with DST this week

- UX review of read/unread options at pilot/support sync today

- What's the deal with staging-test-with-rebase? It takes forever and often flakes -- is the value we get out of it worth the pain?

    - Runs testinfra, so very valuable

    - Upgrading vagrant boxes on OS image would cut down runtime

    - Final reboot sometimes times out, maybe worth investigating reboot module behavior

    - Perhaps switch to running nightly and/or release branches


# Allie
 
*Yesterday:*
- Added regression test around adding source widgets to the cache and rebased: https://github.com/freedomofpress/securedrop-client/pull/1114 (merged today)
- Opened 3 SecureDrop PRs that updated pre-release docs in sections, addressed review feedback
- Worked on https://github.com/freedomofpress/securedrop-client/issues/1074

*Today:*
- Continue work on https://github.com/freedomofpress/securedrop-client/issues/1074
- Around to respond to review comments for docs PRs
- Run through client PRs and see if any can be closed fairly easily

*Blockers or Asks:*
- None
 
# Conor
 
*Yesterday:*
- Reviewed Allie's docs updates
 
*Today:*
- Resume review ^^
- Dig up upgrade boxes ticket for staging-test-with-rebase
- Stretch goal: https://github.com/freedomofpress/securedrop-workstation/pull/528 
 
*Blockers or Asks:*
None, ping me for hardware approvals
 
# Erik
 
*Yesterday:*
- Sprint planning prep
- Read/unread and associated followup
- SD support

*Today:*
- Cont'd on sprint planning prep
- Back to issues/PR curation
 
*Blockers or Asks:*
None right now
 
# John
 
*Yesterday:*

- PTO
 
*Today:*

- comms catchup
- https://github.com/freedomofpress/securedrop-client/issues/1108
- https://github.com/freedomofpress/securedrop-debian-packaging/pull/156
- review hunting?

*Blockers or Asks:*

- https://github.com/freedomofpress/securedrop-sdk/pull/124, https://github.com/freedomofpress/securedrop-client/pull/1115 -- Kushal, could you recheck?
 
# Kev
 
*Yesterday:*
- Kernel updates

*Today:*
- ^^
- Hardware asks for QA
- Back to testinfra fun

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 
*Tomorrow:*
 
*Blockers or Asks:*

# Mickael
 
*Yesterday:*
- Reviewed single-stage updater PR
- Catching up as part of transitioning to Lead Dev role

*Today:*

*Blockers or Asks:*
- Poke me if you need my eyes on anything

# Nina
 
*Yesterday:*
 
*Today:*

*Blockers or Asks:*

# Ro
 
*Yesterday:*
- Support+ DST comms, weekend redmine cleanup
- small support investigation (9980) 
- Staging env learning time (a little)

*Today:*
- meetings!
- Workstation backup story investigation
- Address 5265 comments from Erik/update test plan (blocked a little on staging environment)

*Blockers or Asks:*
- 15-min lightning round with someone on the topic of testinfra tests and/or Qubes staging best practices if possible

