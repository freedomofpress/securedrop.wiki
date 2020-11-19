Participants (alphabetical): Allie, Erik, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

## SecureDrop Workstation 0.5.1 

- Recap of u2mfn issue
https://github.com/freedomofpress/securedrop-workstation/issues/644

Fix should resolve, but must make sure to switch to apt-test prior to provision-all run

Still aiming to get release out today. We'll notify users to undo salt package pinning, if it is in place, before then.

## Slack integrations

- (John) It's difficult to find conversations in the #securedrop channel on Slack. Perhaps we can limit notifications by repo -- have workstation stuff to #securedrop-workstation, other stuff to #securedrop. Or a single channel just for notifications?

- (Allie) Should we just rely on GitHub's own notification system

- (Kushal) I find GitHub's notifications very broken, I really like to use Slack. I would vote for a single feed on Slack.

- (Kev) Is the issue that the conversations get lost between the notifications? Should we direct them somewhere else?

- (Mickael) We can experiment with a notifications channel, refer to them by link in Slack

- (Kev) Is there a collapsible version of e.g. PR integrations

- (Allie) That could be useful. May still want to send some notifs to #securedrop

# Allie
 
*Yesterday:*
(PTO)

*Today:*
- Catch back up on open client PRs and reviews
- Provide SDK PR Review

*Blockers or Asks:*
- None

# Erik
 
*Yesterday:*
- Accounting/payroll transition
- 0.5.1 fresh install test, hit u2mfn issue

*Today:*
- 0.5.1 QA
- Docs reviews
- Accounting/payroll transition
- A bit of work on git tutorial
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- asset packaging tests
- review of threat model changes
- meetings
- reviewed a couple of DrG issues
 
*Today:*

- submitting qa_loader seen PR
- dealing with bugcrowd flurry
- another meeting
- trying to get somewhere with LFS automation
 
*Blockers or Asks:*

- none
 
# Kev
 
*Yesterday:*
- Upgrade scenario for 0.5.1

*Today:*
- Support
- codecov.io is now ready
- 0.5.1
- git tutorial fun
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
* Reviewed gitlfs package https://github.com/freedomofpress/securedrop-dev-packages-lfs/pull/73/ for u2mfn
* Started digging into staging-rebase for focal https://github.com/freedomofpress/securedrop/pull/5638
* Started reviewing https://github.com/freedomofpress/securedrop/pull/5571
* Filed https://github.com/freedomofpress/securedrop/issues/5642

*Tomorrow:*
* next tasks + review 
*Blockers or Asks:*
 * none

# Mickael
 
*Yesterday:*
 - u2mfn testing
 - documenting next steps for paxctld in focal, see https://github.com/freedomofpress/securedrop/issues/4134
 - ux research interview w/ martin

*Today:*
 - ux research interview
 - Workstation 0.5.1 (and kernel metapackage?) release w/ Kev

*Blockers or Asks:*
- None

# Nina
 
*Yesterday (7h):*
- SupportSync (tor.onion URL things)
- Dress rehersal w/ Martin/Erik
- Final prototype polishes (enabling re-ordering)
- Comms w/ participant
- Prep synthesis worksheet: https://docs.google.com/spreadsheets/d/1B3BWfaQ8RwxmM30yiUUuL1TQrvcjtqHpJwSviVv1eBU/edit?usp=sharing

*Today:*
- Review research prep w/ Mickael
- Finish re-ordered script details
- First Safe Delete UxR participant!
- Debrief w/ Mickael
- Finish SD quikie tees options
 
*Blockers or Asks:*
- Mickael! We need 30min after our session today to do synthesis work. :)

# Ro
 
*Yesterday:*
- Support comms + meetings
- Bit of time looking at https://github.com/freedomofpress/securedrop/issues/5377 / #5640
- Needfinding meeting with DST team

*Today:*
- Support comms
- continue testinfr/ansible learning via #5377
- v3 docs PR
- might mark #5265 ready for review even though I have not run testinfra tests locally, but will note this in the PR
- Onion names requests + IVFs, I swear

*Blockers or Asks:*
- none    