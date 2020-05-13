Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

- SecureDrop 1.3.0
  - Going through release docs, backporting final docs changes
  - Aiming for release by 4PM eastern

- SecureDrop Workstation RPM release

    - Later today RPM will be ready for testing, intended to be used in 'staging' mode

    - Mickael: Removing CI-built artifacts as part of upload

    - Proposed procedure for testing: set your SecureDrop Workstation enviroment to staging -- this will pull RC RPM and nightlies

      - check if 0.3.0-rc1 is on https://yum-test.securedrop.org/workstation/dom0/f25/

      - we also want to validate update path, this needs to wait a bit for further clarification of the update procedure, e.g., follow similar process as with SD releases


- Support/Pilot Sync
   - yes: will debrief on latest interviews + other support/pilot happenings

- Client Sync will be cancelled, Jen/Allie will sync up on Qt shenanigans

# Allie
 
*Yesterday:*
- Continued work on integration tests for GUI styles: https://github.com/freedomofpress/securedrop-client/pull/1082
- Taking half day PTO to make up for yesterday and today's appointments

*Today:*
- Continue on integration tests for GUI styles
- Continue discussion about how to handle major bugs in Qt, catch up on discussion:https://github.com/freedomofpress/securedrop-client/issues/273#issuecomment-627293852

*Blockers or Asks:*
- None

# Conor
 
*Yesterday:*
- Reviewed version syntax discussion in https://github.com/freedomofpress/securedrop-workstation/issues/540
 
*Today:*
- Reviewed and SDW RPM rc PR https://github.com/freedomofpress/securedrop-workstation/pull/550
- Reviewed and merged SDW docs touch-up 
- Will perform testing of SDW 0.3.0~rc1 once deployed to yum-test
- Standing by to unblock short-term review for release
 
*Blockers or Asks:*
- None
 
# Erik
 
*Yesterday:*
- SecureDrop 1.3.0 Messaging
- Filed https://github.com/freedomofpress/securedrop/issues/5249 based on Mickael's QA report, IMO low priority (session-related follow-up)
- More work on custom development proposal, to discuss today
- Was able to complete SD staging setup on Qubes (built RC2 debs for this purpose), feels pretty magical

*Today:*
- Post SD 1.3.0 Messaging when ready
- Try to use SD staging setup w/ RC2 debs & nightlies & maybe even an RC RPM, oh my! Currently hitting "Failed to resolve" errors with securedrop-admin, though :( 
- Some support discussions re: use of Salesforce for newsroom services

*Blockers or Asks:*
None
 
# Jen
 
*Yesterday:*
- reviewed/merged small PR in followup from workstation QA 1090 in client
- chatted more with john a bit about deletion
- chatted with kushal about the pyqt packaging situation, deets in tickets
 
*Today:*
- if i am needed for release, lmk else i'm gonna be responding to kushals comment on 1022
- then pickin up next sprint task
 
*Blockers or Asks:*
none

# John
 
*Yesterday:*

- https://github.com/freedomofpress/securedrop/issues/5233
 
*Today:*

- https://github.com/freedomofpress/securedrop/issues/5233
- release QA? or sprint issues

*Blockers or Asks:*

- None
 
# Kev
 
*Yesterday:*
- link fixes in docs to get weekly CI workflow working again
- backported docs updates, i18n pr - raised Q about squashing commits
- 1U QA

*Today:*
- Release SD 1.3.0

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Reviewed and merged https://github.com/freedomofpress/securedrop/pull/5242
 * Reviewed and merged https://github.com/freedomofpress/securedrop-client/pull/1087/
 * Researched on https://github.com/freedomofpress/securedrop-client/issues/273 
   - got better ideas after chatting wtih Jen
   
* https://github.com/freedomofpress/securedrop-client/pull/1022#discussion_r421832292 commented on Jen's change
*Tomorrow:*
 https://github.com/freedomofpress/securedrop-client/issues/273#issuecomment-627293852
*Blockers or Asks:*

# Mickael
 
*Yesterday:*
- Builder updates for release https://github.com/freedomofpress/securedrop/pull/5250 and backport https://github.com/freedomofpress/securedrop/pull/5251
- Reviewed https://github.com/freedomofpress/securedrop/pull/5247
- Opened https://github.com/freedomofpress/securedrop-workstation/pull/550
*Today:*
- Help w/ release as needed
- Release securedrop-workstation-dom0-config RC1
*Blockers or Asks:*
- Any objections with cleaning up all CI-built RPMs from the dev lfs repo, preserving the 0.2.4 release rpm , the to-be-built 0.3.0~1 rpm and the Template RPMs

# Nina
 
*Yesterday:*
 
*Today:*

*Blockers or Asks:*

# Ro
 
*Yesterday:*
- Finished rc2 QA
- SD Meetings, DST standup
- Misc support comms, meeting scheduling (updates are in Wire) 
 
*Today:*
- Minor redmine reorg
- Support comms (writing decommissioning instructions)
- Salesforce mtg this afternoon
- Provision all the Qubes
- possible Workstation QA if needed

*Blockers or Asks:*
- Ask: light review on decommissioning instructions (not super urgent): Mickael? 
- Ask re Redmine: would like to add FPF-tags to Issues view, will discuss async for cross-team visibility if no one minds

