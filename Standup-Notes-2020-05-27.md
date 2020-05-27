Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

- SF instance issues
  - Client reporting DB constraint issue on sync
  - Jen will investigate further

- SecureDrop Workstation RPM Release 

  - Final testing needs
     - Kev to test upgrade path per https://github.com/freedomofpress/securedrop-workstation/wiki/Workstation-dom0-QA-testing
     - Ro to take a stab at manual docs for updating fedora-31
  - Scheduling a time for the release
     - If no issues discovered in QA today, aiming for release tomorrow AM EDT

- SecureDrop Client Release check-in
  - Final testing needs
  - Scheduling a time for the release
  - Kushal point person to test latest client nightlies

- Support portal update

# Allie
 
*Yesterday:*
- Reviewed Jen's PR to remove duplicate jobs
- Worked on potential-crashers issue
- Wrote up thoughts about the docs branching/release strategy after meeting with Jen during her office hour - discussion happening https://github.com/freedomofpress/securedrop/issues/5081#issuecomment-631683557
- Wrote up thoughts about UI test coverage and functional test coverage in general - discussion happening https://github.com/freedomofpress/securedrop-client/issues/1004
- Looked into what it would mean to remove jobs from the queue to clean up in case a source is deleted at the same time there are a ton of message/reply downloads (edge case/ refactor) - discussion happening https://github.com/freedomofpress/securedrop-client/issues/1095

*Today:*
- Will test Jen's PR one more time before approving
- Respond to Kushal's review of the stylesheet refactor and testing PR
- Continue to work on potential-crashers issue

*Blockers or Asks:*
- None

# Conor
 
*Yesterday:*
- Merged/deployed workstation rpm 0.3.0-rc2
- Upgraded SF qa test instance to securedrop-app-code=1.3.0 (stable, was on ~rc2)
- Assisted with support portal migration (finished)
 
*Today:*
- Review support portal changes
 
*Blockers or Asks:*
- Ping for immediate review, otherwise attention elsewhere

# Deeplow
- doing masters on qubes usability!
 
# Erik
 
*Yesterday:*
- Merged Kev's docs PR, reviewed another
- QA of RPM, successfully upgraded to fedora-31 (but from RC1 to RC2, so not a perfect test); re-tested sys-usb flow as well
  - Two issues, Salt error in output & progress bar stalling at 95%
- Redmine 4 migration completed

*Today:*
- More testing as required
- Backlog & user story grooming
- Aiming to submit Internews fellowship proposal

*Blockers or Asks:*
None

# Jen
 
*Yesterday:*

- thought a bit about client/#1095, looks like that should be resolved in a future release so not a 0.2.0 release blocker (but thanks for reporting)
- did a little final testing and merged john's deletion PR, looks great
 
*Today:*

- made request'd changes to client/#975, if looks good we'll need to figure out merge strategy given 0.2.0 (probably merge 0.2.0 and pause client nightly is the best way to proceed)
- I can investigate SF instance issues reported today
- Still owe dev docs run through
 
*Blockers or Asks:*
- none
 
# John
 
*Yesterday:*

- #31
 
*Today:*

- more #31

*Blockers or Asks:*

- None, may want to discuss #31 later today
 
# Kev
 
*Yesterday:*
- Updated docs PR per review
- Reviewed community PR re: invalid password length, requested changes
- Upgrade testing boxes, closing out 1.3.0
- Workstation QA
*Today:*
- Workstation QA
- Kernel fun

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Review of https://github.com/freedomofpress/securedrop-client/pull/1082
 * Went back to my first_ever_screenshot_test branch, will create a draft PR.
*Tomorrow:*
 - QA of Client nightlies
 * picking up reviews
*Blockers or Asks:*
* None

# Mickael
 
*Yesterday:*
- 0.3.0-rc2 RPMs
- Key update PR for sys-firewall
*Today:*
- Comment on Erik's QA tickets
- Tests for Updater.py changes to support signing key update in sys-firewall
- Will push changes up and open draft PR in interim for discussion
- 0.3.0-rc2 QA if required

*Blockers or Asks:*
None

# Ro
 
*Yesterday:*
- Support comms/pinging some folks re downtime
- meetings
- lightly revised contract for specific org 
- Qubes workstation 

*Today:*
- Support comms
- DST comms (followup with some previous clients)
- Sprint tasks
- 1st pass at fedora 31 manual upgrade docs
- bit of afk to mail a laptop to David

*Blockers or Asks:*
- none

