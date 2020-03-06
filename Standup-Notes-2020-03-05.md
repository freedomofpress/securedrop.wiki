Participants (alphabetical): Allie, Conor, Erik, Jen, John, Mickael, Nina
 
# Topics and Call-outs
- fedora-30 salt workaround: https://github.com/freedomofpress/securedrop-workstation/issues/485#issuecomment-595244676
- make clean for staging/prod https://github.com/freedomofpress/securedrop-workstation/issues/483
- quick chat about wbaid proposal for string customization - https://github.com/freedomofpress/securedrop/issues/5146

# Allie
 
*Yesterday:*
- Reviewed and merged a couple client PRs
- Trying to repro the missing reply and reply temporarily reappearing (ghost reply) issue
- Able to repro "Failed to delete at server" error which seems related to strange behavior in the source list where the wrong source appears to be deleted
- Able to repro crasher where creating a new source after deleting a source tries to add the new source to an nonexistent conversation view

*Today:*
- Will investigate the two issues I was able to repro and continue reporting on findings until I'm ready to make fixes
- Will continue to try to repro issues I haven't seen yet
- Review of other people's PRs as needed
 
*Blockers or Asks:*
 - None

# Conor
 
*Yesterday:*
- Investigated updater issues
- Submitted logging cleanup
 
*Today:*
- Investigate changing sd-proxy to non-whonix template
 
*Blockers or Asks:*
None
 
# Erik
 
*Yesterday:*
- Updated & corrected docs in various places consistent with recent changes
- Misc. support follow-up
- Reached out to DST folks for updates to training resources & coordination for on-sites
- A bit of light QA to repro deletion issues
 
*Today:*
- Flesh out some empty placeholder sections in the FAQ and Journalist Guide, may just add to existing PR
- Pilot-related comms
- More QA as time allows
 
*Blockers or Asks:*
None (waiting for Kev/Ro's return for docs reviews)

# Jen
 
*Yesterday/since last standup:*
- Looked at and fixed one of the deletion issues (#856)
- Reviewed the fedora optimization updater change - if someone else wants to review or comment tell me in the next 10 mins else I'm going to merge after this
 
*Today:*
- Started looking at #857 yesterday, had trouble reproing but gonna take another look today with fresh eyes
- Prioritizing reviews to unblock other folks, next in my queue is 870 (blocked UI on application start), also will review functional tests today or tomorrow
 
*Blockers or Asks:*
- None
 
# John
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Kev
 
On-site
 
# Kushal
Traveling
 
# Mickael
 
*Yesterday:*
 - reviewed/merged https://github.com/freedomofpress/securedrop-workstation/pull/475
- salt issue https://github.com/freedomofpress/securedrop-workstation/issues/485

*Today:*
- review https://github.com/freedomofpress/securedrop-workstation/pull/487
- If no one else wants to implement, can look at workstation #483 (make clean) 
*Blockers or Asks:*
- none

# Nicholas

* Today:*

  - Finished off solution to #846 (blocked UI when client starts with large number of locally stored sources). See DRAFT PR #870 for all the fun (type 2) things therein. Feedback welcome please..!
  - Investigated #849 (download icon appears while mouse-over on downloading). I can't reproduce -- see comment and screenie therein.
  - Fixed #711 (updated keyhole in barre) via new PR #871. Nina, please check.
  - Fixed #523 (alignment of star with source name in source list items) via very small PR #872. Nina, again please check and let me know. Thanks Erik for the kick about stars. ;-)
  - Made a start on #847 (copy / layout for no source selected).

* Blockers/Asks:*
  - None.
  - Not an FPF day for me tomorrow.
  - On Monday I'll continue to work down Nina's UI polish wishlist.
    
*Blockers or Asks:*
 
# Nina
 
*Yesterday:*
- File UI polish issues
- Pending delete flow
 
*Today:*
- Organize more post-beta polish work
- Updates to delete flow as needed
- Draft for sdw-notify UX for post-beta

*Blockers or Asks:*
None
 
# Ro
 
*Yesterday:*
 
*Today:*
    
*Blockers or Asks:*
        
      