Participants (alphabetical): Allie, Conor, Erik, Heartsucker, Jen, John, Kevin, Kushal, Mike (async), Mickael

# Topics and Call-outs

- (Erik) Initial report-out on deletion testing
- Molecule pain points
- Python3 transition - securedrop-app-code depdenencies
- (Kev) Submit errors in QA

# Release update

- Pushed 0.12.2 release branch, John has uploaded Debs to apt-test
- Please find the QA matrix in the release issue

# Allie

*Yesterday:*
- Worked on new client launch behavior.

    - The login dialog now starts before starting the main window.

- Ran into a blocker after pulling in the latest changes from SecureDrop: now unable to run the client because docker networking isn't set up properly for me.

*Today:*
- Resolve blocking issue mentioned above.
- Plan out work for https://github.com/freedomofpress/securedrop-workstation/issues/241#issuecomment-484223954 with Kushal.
- Continue work on login for the client.

    - Work on wiring up the application to exit when the login dialog closes before launching the main window.

- If there is time, work on adding offline behavior.

*Blockers:*
- I am blocked. I can't work on the client until I resolve the issue mentioned above.

# Conor

*Yesterday:*
- Mostly non-SD backend triage

*Today:*
- Update SF instance to Xenial
- Coordination on 1U as needed

*Blockers:*
None

# Erik

*Yesterday:* 
- Misc. support loose ends
- Deletion investigation in prod
- Non-SD work

*Today:*
- A bit more deletion testing, formal report
- Back to support portal docs

*Blockers:*
None

# Heartsucker

Not doing FPF work today

# Jen

*Yesterday:*

- Mostly meetings and then PTO

*Today:*

- Quick review of https://github.com/freedomofpress/securedrop/pull/4353 first since it's fixing broken dev env
- Will help with any 0.12.2 bugs as needed
- Else gonna do the type hinting for client

*Blockers:*
- None

# John

*Yesterday:*
- Was trying to tackle one of the last TBB flakes
- Trying to help Allie with Docker
- Getting debs up on apt-test

*Today:*
- Hardware QA on NUCs
- Help Allie as needed

*Blockers:*
None

# Kev

*Yesterday:*
Reviewed PR for build containers

*Today:*
1U testing, then moving to another scenario

*Blockers:*
None

# Kushal
 
*Today:*
 - Reviewed and merged sdk docs PR from heartsucker
 - Started updating the APIProxy tests for sdk, and was stuck for hours to find all failures and now ready for new PR
 - Will sync up with creviera and then create the PR
*Tomorrow:*
 - QA
 - Travel to SF
*Blockers:*
- None

# Mickael
 
*Yesterday:*
- Release tasks

*Today:*
- QA and release tasks
    
*Blockers:*
None

# Mike (async)
 
*Yesterday:* Testing on the support portal for feature breakage on version bumps
 
*Today:* More of that ^^ and more GKE private network testing :(
    
*Blockers:* GCP networking is hard