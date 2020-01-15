Participants (alphabetical): Conor (async), Erik, Jen, John, Kevin, Kushal (async), Mickael, Nina, Ro (async)
 
# Topics and Call-outs

- VM rename: Went with sd-svs -> sd-app; sd-export-usb -> sd-devices, sd-svs-disp -> sd-viewer; see https://github.com/freedomofpress/securedrop-workstation/pull/407 and #285 if you have initial comments
  - Staging VMs need to be renamed, probably sd-app-server and sd-mon-server
- Support sync? (ro: I don't think we need cross-team support sync this week!)
- Should we be using Gitter more vs Slack for development conversations?
 
# Conor (async)
 
*Yesterday:*
- S3 -> git-lfs migration work (https://github.com/freedomofpress/securedrop-debian-packaging/pull/124), thanks to Jen for prompt review
 
*Today:*
- Starting on the RPM signing story, switching to metadata rather than packaging sigs
- there's a wrench in that (will comment in #securedrop since conor isn't in here)

*Blockers or Asks:*
- PSA: packaging repo now requires lfs, no more S3
 
# Erik
 
*Yesterday:*

- Hiring
- Got Nina set up on workstation docs env, Git workshop still TK
- Rename PR
 
*Today:*

- Follow-up on PR above ^^
- More granular planning for weeks before pilot launch

*Blockers or Asks:*

Final comments on proposed rename
 
# Jen
 
*Yesterday:*

    reviewed the git-lfs changes 

    Wrote a design doc for the 5 day update behavior (this is the behavior we’re going to implement after mickael’s update PR is merged, which will be done repurposing pierwill’s PR) - in https://github.com/freedomofpress/securedrop-workstation/issues/236#issuecomment-573910508

    some review of Updater and review of a few other PRs

 
*Today:*

    first figuring out what is going on with a weird git-lfs error im seeing on pulling our wheels in CI in the client repo, until then build CI is currently broken: https://github.com/freedomofpress/securedrop-client/pull/699

    gonna look again at the syslog PR in the client repo 

    pick up another ticket

 
*Blockers or Asks:*

- None
 
# John

PTO
 
# Kev
 
*Yesterday:*
- Put live securedrop-workstation-docs repo, reviewed Ro's PR into it
- Procurement of new 1U SD hardware

*Today:*
- Reviewing SD core PR list
- Test plan for workstation
- Support
 
*Blockers or Asks:*
None

# Kushal
 
*Today:*
 * For https://github.com/freedomofpress/securedrop-security/issues/18  identified few points (took a lot of time, also discussion with upstream etc)
 * Rework https://github.com/freedomofpress/securedrop-client/pull/692 and pushed up, will redo the others after this one gets merged
 * Started https://github.com/freedomofpress/securedrop-workstation/pull/396/files for review
 
*Tomorrow:*
 - Based on feedback
*Blockers or Asks:*
 - None

# Mickael
 
*Yesterday:*
- Working on update script & test coverage

*Today:*
- ^^
- Cont'd on sprint

*Blockers or Asks:*
None
# Nicholas

*Today:*
  * Submitted PR for latest message preview in source list: https://github.com/freedomofpress/securedrop-client/pull/698 This highlighted #699 which Jen is currently looking into.
  * Continuing to work on inline conversation updates (https://github.com/freedomofpress/securedrop-client/pull/688). Updating the existing unit tests is taking longer than I expected (I changed a bunch of method signatures and the behaviour of existing tests also has to change to reflect the new implementation). This is mostly done (down to 3 failing tests, started with 20+). I expect this to be finished tomorrow morning at the latest. Will remove "draft" from related PR.

*Blockers or Asks:*
  * None.
  * Tomorrow will just pick up next ticket on sprint backlog for SD-client. Happy to take suggestions on what I should be doing. Thanks..!
   - https://github.com/freedomofpress/securedrop-client/issues/288

# Nina
 
*Yesterday:*
 
*Today:*
    
*Blockers or Asks:*
 
# Ro - async - *trying a new low-meeting Tuesdays approach for productivity*
 
*Yesterday:*
- DST calendar/conference planning & regular standup
- Support comms/tasks
- Mac documentation for RTD (securedrop workstation docs)
 
*Today:*
- First pass at SecureDrop Workstation docs - journalist guide; will be prioritizing docs next day or so to enable review/feedback
- Meeting @ 5:15 with kog & an individual with ongoing interest in SecureDrop  

*Blockers or Asks:*
*Asks*
- If you are finalizing any conferences/events you'll be attending in 2020, or have any events you think SecureDrop specifically should have a presence at, please let me know--I'd like to identify some priorities      
- If you have opinions about the safety of SecureDrop in India, please ping me to discuss      