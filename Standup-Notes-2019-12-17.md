Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina (async), Ro
 
# Topics and Call-outs

- Ro: Support sync? No, can cancel
- Jen/Allie: Client mtg? Cancel as well

- Install python concurrent.futures by default to improve first install experience?
  - Yes, but let's keep investigating divergence

# Allie
 
*Yesterday:*
- Created follow-up issue for export to keep devices unlocked: https://github.com/freedomofpress/securedrop-export/issues/40
- Merged PR: There's now a failure indicator next to failed replies
- New PR: applicational model changes https://github.com/freedomofpress/securedrop-client/pull/666

*Today:*
- Picking up #23 to add printer preflight checks -- lets us start printer VM if it's not already started
- Picking up issue to move deletion to general queue

*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*
- Started on Valid-Until for apt-test, incomplete
- Mostly non-SD tasks
 
*Today:*
- Continuing Valid-Until changes for apt-test
- Meeting/interview-heavy day
 
*Blockers or Asks:*
- Requesting group discussion of v3 requirement for SDW
 
# Erik
 
*Yesterday:*
- Light hiring follow-up
- Migrate another workstation to Whonix 15, ran into https://github.com/freedomofpress/securedrop-workstation/issues/380 (Mickael says cleaning salt prior to prep-salt might resolve such issues)
- Cont'd pre-holiday issues review, focused on client repo
- Tiny PR for AppArmor PR template
- Poked briefly at print; will need to carve out some time to add my drivers in a branch for add'l testing
 
*Today:*
- Cont'd pre-holiday issues review, focusing on workstation repo and lining up network-related issues in backlog per previous discussion
- Hiring (panel interview support)
- Write up proposed UX follow-up to `/generate` PR by DrGFreeman per discussion yesterday
- Support follow-up
- Check-in on renaming discussion, attempt to nudge towards consensus (aiming to get PR in for review tomorrow)

*Blockers or Asks:*
None

# Jen
 
*Yesterday:*
- was looking at some odd securedrop-proxy behavior with john
- made changes to my sd-log vm PR
 
*Today:*
- Poke at Allie's modal PR: https://github.com/freedomofpress/securedrop-client/pull/666
- securedrop-export refactoring fun!
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- https://github.com/freedomofpress/securedrop-proxy/issues/13
  - tests took more doing than expected
 
*Today:*

- finishing securedrop-proxy#13 
- https://github.com/freedomofpress/securedrop-workstation/pull/379, which I didn't get to
- https://github.com/freedomofpress/securedrop-client/issues/402
 
*Blockers or Asks:*

- None
 
# Kev
 
*Yesterday:*
- Testing `/generate` PR by DrGFreeman
 
*Today:*
- Support
- Updated PR for change to source docs
- LGTM config PR: https://github.com/freedomofpress/securedrop/pull/5076
- Investigating use of Ansible reboot module to resolve timeout issues

*Blockers or Asks:*
coffeeee
 
# Kushal
 
*Today:*
 
 * Started reviewing securedrop-log changelog for debian package #114
 * Filed https://github.com/freedomofpress/securedrop-debian-packaging/pulls/#115 to add the changelog for 0.0.3 of securedrop-log
 * Commented on the idea at https://github.com/freedomofpress/securedrop-log/issues/6
 * Starting with https://github.com/freedomofpress/securedrop-workstation/issues/321  PR is up for review at https://github.com/freedomofpress/securedrop-workstation/pull/381 
 * While trying to attach my Yubikey to work vm is causing Fedora 30 vm to crash (debugging this one), did not find the cause
 * Reproduced https://github.com/freedomofpress/securedrop-client/issues/644
 
*Tomorrow:*
- PR review, follow-up on v3 support as needed
 
*Blockers or Asks:*
 - None

# Mickael
 
*Yesterday:*
- Reviewed securedrop-log
- Reviewed conor's make clean improvements
 
*Today:*
Kev's docs pr: https://github.com/freedomofpress/securedrop/pull/5078
First pass at v3 support: https://github.com/freedomofpress/securedrop-workstation/pull/381

*Blockers or Asks:*
AppArmor PRs (Conor will review)

# Nick

*Today:*

  * Installed Qubes on my sacrificial laptop. It appears to work.
  * Setup development environment on my primary laptop.
  * Started looking at / refamiliarising myself with codebase in order to create fix for https://github.com/freedomofpress/securedrop-client/issues/415
  * Created a PR for a very trivial doc change in the README so Sqlite3 command is available from a clean setup https://github.com/freedomofpress/securedrop-client/pull/669 
    
*Blockers or Asks:*

  * Qubes howto for sd-client..? Ping me links via Slack. :)
  * Tomorrow I intend to address #415 and have a go at testing on Qubes hopefully resulting in a PR.
 
# Nina (async)
 
*Yesterday:*
- UX/mox for Dr G too-many-tabs PR
- Recovered Qubes laptop from that shady Erik guy!
 
*Today:*
- Travel 'till ~2pm PST
- Create issue for post-DR-G PR follow-up (w/ artwork/Zeplin things in it)
- Get first rev mox to Kev/Ro for "You're logged out, click the cute broom icon!" Source UI page
    
*Blockers or Asks:*
- Scheduling a Qubes UX meeting today w/ Marek/Marta, to happen next week and/or 1st/2nd wk in Jan... if anyone wants in on that, DM or @ me in Slack! Marta seems excited to iterate on things w/ me, and to get things in as soon as she can... So: yayz!
 
# Ro
 
*Yesterday:*
- SOPS access yay!
- DST meetings, ticket cleanup
 
*Today:*
- More ^^, support follow-up, providing backup to Olivia
- Looking to connect w/ Harris re: UA issue
- Reviewing DST proposal w/ Harlo
    
*Blockers or Asks:*
None