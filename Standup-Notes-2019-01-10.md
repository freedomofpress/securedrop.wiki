Participants (alphabetical): Conor, Erik, Jen, Kevin, Kushal, Mike, Mickael

# Agenda for extended discussion

- Xenial channel(s) apt hosting strategy 

Conor: To test Xenial channel, we need to cover both SecureDrop packages & Tor. Should we have two prod & two test repos? Probably yes -- in which case we may want to convert existing repo to aptly VPS, to have consistent developer workflow.

Mike/Conor: Shift into existing apt-test repo? 

Consensus:

- Fold Tor packages into apt-test repo
- Add Xenial channel to apt-test
- For all references to tor-apt on staging, we'd point to apt-test

- Xenial upgrade: Please review/comment on https://github.com/freedomofpress/securedrop/issues/3965

# Conor

*Yesterday:* Mostly review, circled back on the upgrade boxes with Kev. Might rebuild those given problems Kev reliably runs into. 

*Today:* Pairing with Mickael on Apache config changes; hope to proceed with review re: PAM common-auth. Potentially review AppArmor changes

*Blockers:* Potentially AppArmor, Kushal mentioned adding steps to reproduce for problems he encountered

# Erik

*Yesterday:* 

- Mainly hiring & sprint planning related tasks, non-SD work
 
*Today:*

- A bit more hiring work
- Support follow-up related to landing page scanner
- Some more timelining/milestone/issue planning for Xenial transition & Workstation alpha
    
*Blockers:*

None

# Jen

*Yesterday:*

- Started cleaning up the Tor Browser branch [removed branch protection, did some cleanup and made the PR]
- Reviewed/merged the UI client refactor PR from heartsucker

*Today:*

- Need to think about what we can do app code wise to modify these error handlers: https://github.com/freedomofpress/securedrop/pull/4023
- Still need to look at the Xenial pgp issue
- Cleanup Tor Browser branch a bit more (thanks for review there)

*Blockers:*

- None

# Kev

*Yesterday:*

A bit of PR review on Conor's 3832

*Today:*

- Syncing with Mickael on building grsec kernels, towards e1000e drivers
- Hoping to start poking at journalist notification re: Xenial
- Possibly more outreach re: 0.10->0.11 issues

*Blockers:*

None

# Kushal
 
*Yesterday:*

(yesterday)

- Poking at do-release-upgrade - left detailed comment on https://github.com/freedomofpress/securedrop/issues/3965
 
*Today:* (tomorrow)

- Will look more at AppArmor changes 

*Blockers:*

None

# Mickael
 
*Yesterday:*
 
Meetings, a bit of progress on Apache config
*Today:*

- more of the above, plus PR review as time allows
    
*Blockers:*

# Mike
 
No SD related work