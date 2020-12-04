Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

## 1.7.0/Focal release strategy

Option A: Release 1.7.0 only when Focal support is fully ready (including EOL notice, full QA of restore from backup, etc.).

Option B: Release 1.7.0 in January from develop, then 1.8.0 in February, with the main 1.7.0->1.8.0 change being Focal support

- (Kev) Note we also have v3 deprecation in flight for same time period. It would be good to have messaging in the JI for that sooner rather than later.

- (Mickael) Does it make sense to warn users about Focal update even if Focal update is not available yet?

- (Kev) Good point. In that case we'd push out 1.8.0 that would work on Xenial but include the message.

- (Mickael) Suppose we do 1.7.0 Xenial only, is there anything else that should land as part of that release?

- (Kev) Can't really think of anything off the top of my head. Requirements updates of any kind, maybe?

- (Mickael) Not sure. cryptography update hasn't been pushed to prod yet.

- (Erik) Downside of a 1.7.0 Xenial-only release?

- (Conor) Downside is two QA periods. But would support a Xenial-only release in January.

- (Mickael) Kev brought up good point about Tor migrations to v3. We've discussed this in the past -- the idea is to make Focal v3-only. That offers a clean break. Thoughts? Any changes required in 1.7.0?
 
- (Kev) One Q that has come up in support was to offer some assistance in pointing people to v3 address from v2.

- (Mickael) Generic warning on source interface might be a good idea. Redirect might be scary.

- (Kev) Let's have a separate discussion about that.

Plan of record:
- 1.7.0 will be Xenial-only. We'll have a dedicated discussion about what, if any, v2/v3 migration related changes may need to ship as part of that release. Tentatively, mid-to-late January release.
     
- 1.8.0 will include support for Focal, and (likely time-limited) support for Xenial. Focal will be v3-only. Release likely mid-to-late February.

# Allie
 
*Yesterday:*
- Review for Kev and John PRs
- Staging troubles :( now working after 4 tries, but ready to finish Molecule upgrade scenario testing for Kev's PR
- Still poking away at UI changes to support smaller window sizes

*Today:*
- Finish Kev review, wait until John's PR is unblocked5
- UX review followup on last-updated date alignment to finish client PR that spruces up the UI a bit

*Blockers or Asks:*
- Rubber duck [resizing elided text to support smaller window sizes]

# Conor
 
*Yesterday:*
- Non-SD work
 
*Today:*
- Review of https://github.com/freedomofpress/securedrop/pull/5597/files (John has already approved)
- Review of https://github.com/freedomofpress/securedrop/pull/5638 - Kushal, if there are any remaining requested-changes, I plan to append and toss back to you for a sanity check
 
*Blockers or Asks:*
- I wish I had a greenscreen setup as slick as Kushal's for videochats
 
# Erik
 
*Yesterday:*
- Focal epic cleanup w/ Conor and Mickael
- SDK testing in Qubes
 
*Today:*
- Participate in 0.4.0 UX review (after this mtg)
- Finish SDK refactor / API proxy reliability improvements

    - Maybe remove testtoken.json and login.txt/logout.txt altogether

- Smaller bits of support follow-up
 
*Blockers or Asks:*
- Reminder: On PTO tomorrow (will join audit call), poke me today if you need me for anything
- Kev will organize backlog grooming tomorrow
 
# John
 
*Yesterday:*

- reviews and meetings
- (^ crypto util PR)
 
*Today:*

- reviews and meetings (more on above)
 
*Blockers or Asks:*

- reviews and meetings
- for reals, loaddata PR (and black, ultimately) is parked waiting on cryptoutil changes (#5600), so if anyone wants to help review that, that would keep things moving
 
# Kev
 
*Yesterday:*
- Admin docs cleanup (org name changes and other fixes)

*Today:*
- ^^
- Mtgs
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Updated #5638 with more changes + new testinfra test for service/sysv script
*Tomorrow:*
 * kanban board + the pydantic pr
*Blockers or Asks:*
 * None

# Mickael
 
*Yesterday:*
- UX research re: Safe Deletion
- Kushal's Focal PR
- Investigate sshd config for Focal
 
*Today:*
- crypto util
- OSSEC alerts, we could also flesh out a bit more 
 
*Blockers or Asks:*
None
 
# Nina
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Ro
 
*Yesterday:*
- 1/2 day
- Support comms
- IVFs + directory entry update
- HTTPS Everywhere ruleset update PR

*Today:*
- Added info to secondary Signal # wiki doc
- Support comms (see Wire for today's support summary)
- DST Redmine walkthrough + prep
- SecureDrop client intake call
- Canadian Press Freedom Project meet n greet call

*Blockers or Asks:*
- none    