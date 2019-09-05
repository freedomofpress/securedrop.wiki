Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael

# Topics and Call-outs

1.0.0:

- John found blocker issue last night related to deletion of files (path of the rqworker). It is already solved, and the PR #4736 got backported. 
- Before cutting RC before afternoon, we want discuss if we want https://github.com/freedomofpress/securedrop/pull/4729 (Adds check for valid v3 config on Admin Workstation) to be in rc2 or not.
-> Yes, should be merged and backported before RC2

Two major issues we saw today while testing rc1:
- Ubuntu apt repos acted too slow for john, jen, kushal, Mickael. Kushal's SD installation failed a few times with timeout.
    - No immediate action, can investigate alternatives if problem persists
- https://github.com/freedomofpress/securedrop/issues/4738 (Journalist UI could not be reached via v3 URL 1.0.0~rc1)


# Allie

*Yesterday:*
- Export (testing in Qubes), debugging `sd-export-usb` vm issues: https://github.com/freedomofpress/securedrop-client/issues/526#issuecomment-528004024

*Today:*
- Cont'd testing on ^^

*Blockers or Asks:*
- None

# Conor

*Yesterday:*
- Began HTTPS cert provisioning process for long-running hardware canary instance

*Today:*
- Working on HTTPS for SDO (securedrop.org) Onion Service (v2)
- Minor re-review on https://github.com/freedomofpress/securedrop-export/pull/6

*Blockers or Asks:*
- Post 1.0, let's acquire HTTPS certs for v3 and document the process (affects provisioning logic)

# Erik

*Yesterday:*
- Mostly completed buildout of fake "nyworld" landing page for SecureDrop Source UI user test, committed to UX repo
- Tested rq changes in dev env

*Today:*
- Ticking final boxes for Source UI user test
- VM testing
- SD support

*Blockers or Asks:*
- None

# Jen

*Yesterday (since last standup) :*

- Reviewed/tested kev's Ansible v3 check
- some other minor 1.0.0 focused review, 1.0.0 support tasks as needed
- added new tor packages to LFS repo
- I found that restore.py needs migration to python 3, i suspect there are might be other areas like that where we forgot to use python 3 so let's pay special attention
- Reviewed ciphersuites proposal
- ICYMI workstation nightly builds are fixed!!!! yeaaaahh

*Today:*

- Re-reviewing on v3 ansible check from kev, latest logic sounds good
- when done with that, whatever 1.0.0 task is next (i.e. next bugfix)
- reconstituting my securedrop hardware instance out of its box

*Blockers or Asks:*

- None

# John

*Yesterday:*

- submission cleanup bug fix
- dev rqworker bug fix
- updating Tor deb version
- translator feedback

*Today:*

- QA

*Blockers or Asks:*

- None

# Kev

*Yesterday:*
- Revisions to test plan

*Today:*
- Reviewed reply bugfix for John
- Updates to Ansible validation PR
- QA on VMs -- attempt to repro journalist UI
- Docs PRs

*Blockers or Asks:*
None?

# Kushal
 
*Today:*

- QA of RC1
- Filed https://github.com/freedomofpress/securedrop/issues/4738 
- random backports

*Tomorrow:*
 - Continue QA
 
*Blockers or Asks:*
- None (other than Apt issues).

# Mickael
 
*Yesterday:*
- Catch-up and non-SD work
- Collab w/ Allie on export
 
*Today:*
- Release management, backporting & reviews
- Addressed comments on securedrop-export docs
- QA
*Blockers or Asks:*
# Ro
0.5 day PTO