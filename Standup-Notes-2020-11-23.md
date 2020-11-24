Participants (alphabetical): Conor, Erik, Kevin, Mickael, Nina, Ro
 
# Topics and Call-outs

## SecureDrop 0.5.2
- Recap of updater issue

    - Test plan - Conor: suggesting no additional QA, proceed with post-release confirmation. Confirm on 0.5.2 that launcher does indeed attempt to update dom0.

    - All SecureDrop Workstation users will have to manually update dom0

    - Release mechanics: Mickael will review prod packages

- Release comms

    - Erik to draft release comms, these will assume Qubes dom0 update followed by forced updater run


## SecureDrop Client release planning
- Seen/Unseen issues in Qubes with system Qt version
- Mickael testing debug mode
- Updating PyQt mode would resolve, but would result in much larger packages
- SD Client release delayed, may happen as late as week of December 7

## Ro part-time announcement
Ro will be transitioning to part-time role at FPF starting in December (next week). Won't be spending as much time on Slack/in mtgs. 
 
# Allie
Sick day
 
# Conor
 
*Yesterday:*
- Prepared 0.5.2 changelog
 
*Today:*
- Pushing out 0.5.2 release, confirming support CLI steps after RPM goes live
 
*Blockers or Asks:*
- None
 
# Erik
 
*Yesterday:*
(Friday)
- Audit mtg, then PTO
 
*Today:*
- Accounting/budget/payroll transition fun
- Support 0.5.2 release as needed
- More UxR outreach
- Other technical work & backlog review as time allows
 
*Blockers or Asks:*
None
 
# John

PTO
 
# Kev
 
*Yesterday:*
(Friday)
- 0.5.2 review; adding tests
 
*Today:*
- Release-related tasks; 0.5.2 RPM smoke tests
- Codecov.io investigation -- why do metrics not match with local coverage report?
 
*Blockers or Asks:*
None
 
# Kushal
Time off
 
# Mickael
 
*Yesterday:*
 - Audit support
 - 0.5.2 review (updater fixes)
 - seen/unseen UI changes, PyQT discreptnecies
 - PyQT debug: https://github.com/freedomofpress/securedrop-client/pull/1089
 - sudo qubes-dom0-update --action=update --refresh

*Today:*
 - PyQT debug docs updates
 - help w/ 0.5.2 release as needed
 
*Blockers or Asks:*
- None 

# Nina
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Ro
 
*Yesterday:*
- Outreach to unresponsive instances and Icinga cleanup of de-commissioned instances (https://github.com/freedomofpress/infrastructure/pull/3051)
- Misc support comms
- 1:1 re my schedule changes

*Today:*
- meetings
- qubes staging +/ molecule learning towards #5377
- run through workstation provisioning workflow (today or tomorrow) in anticipation of new pilot participants
- finishing sprint tasks

*Blockers or Asks:*
- none    