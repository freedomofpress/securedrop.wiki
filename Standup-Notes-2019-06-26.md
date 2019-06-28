Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina

# Topics and Call-outs

- RM package upload duties for SD core - current or future RMs, please review proposed process for dev packages: https://github.com/freedomofpress/securedrop-debian-packaging/issues/63 
- Export flow packaging of files/config/drivers/scripts
  - https://github.com/freedomofpress/securedrop-workstation/issues/274
  - https://github.com/freedomofpress/securedrop-workstation/issues/271

- using git instead of s3 for wheels
- if anyone has smart ideas regarding this issue: ^^ https://github.com/freedomofpress/securedrop-debian-packaging/issues/63 (would like to do this soon because building rc packages should be automated)

# Allie

*Yesterday:*
- Merged a fix for #432 for sending reply ids inside custom queue job exceptions so that we can know specifically which reply has failed to send and show it the user.
- Reviewed some shiftzero PRs.
- Submitted two new PRs for styling the login window.

*Today:*
- I am starting to look into what needs to be done to get first and last names into the client.
- Review https://github.com/freedomofpress/securedrop-client/pull/440
- Will open a new login window ux ticket to capture things like polishing the underline used for the offline link.

*Blockers or Asks:*
None

# Conor

*Yesterday:*

- Automatic repo publishing logic for apt-test logic

*Today:*

- Reviewing mickael's PR re: dist-upgrade
- Working on onion services for FPF-operated services which have not been stable

*Blockers or Asks:*
- HTTPS config discussion w/ Mickael

# Erik

*Yesterday:*
- Sprint planning & associated follow-up
- Docs PR for first round of screenshots updates - https://github.com/freedomofpress/securedrop/pull/4557
- Interview for Newsroom Services Coordinator role
- Assorted support work, targeting 2-3 SD installs in as many months

*Today:*
- Hiring follow-up
- Client planning / 0.2.0 alpha review
- More support-related administrative work
- Cont'd survey outreach
- Second round of screenshot updates

*Blockers or Asks:*
- Review on first round of screenshot updates whenever someone has a moment: https://github.com/freedomofpress/securedrop/pull/4557

# Jen

*Yesterday:*

- put up rc1 packages, test plan is up on wiki, lmk if there are any issues
- bandit unpinned in securedrop-client
- implemented handling of RuntimeError so that if files are not downloaded without issue then they get automatically rerun and tested in Qubes

*Today:*

- review login style changes in client
- last step in CD for nightly workstation debs (git commit the packages to master in the lfs repo)
- review Python 3 changes when ready!

*Blockers or Asks:*

- None

# John

*Yesterday:*
- Python3 dev env changes -- down to the usual CI flakes
- Getting Qubes dev env functioning
- Updated translations in Weblate

*Today:*
- ^^
- Filename extraction

*Blockers or Asks:*
- Need some help w/ Qubes env

# Kev

*Yesterday:*
- Reviewed John's functional testing chnages
- Spent more time on pytest rebase/rewrite

*Today:*
- Support work
- Starting testing of 0.14.0 RC1 (fresh install)

*Blockers or Asks:*
None

# Kushal
 
*Today:*
 - Reading the client source code (everything changed from the begining of time).
 - Created draft PR for https://github.com/freedomofpress/securedrop-client/issues/412 at https://github.com/freedomofpress/securedrop-client/pull/445
 - Reviewed and merged https://github.com/freedomofpress/securedrop-debian-packaging/pull/61
 - Started going through the screenshots but got bored. Will have to build docs to view it in a better way.
 - Also managed to fix my prod vm creation issue (was failng before due to timeout on kernel install step).
 - UX meeting
*Tomorrow:*
- Finish up 445 on securedrop-client
 
*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
- Opened PR for fixing a couple of small things for kernel updates for securedrop workstation
- Some work on printer export workflow -- works w/ Brother printers, trying to get access to HP printer
 
*Today:*
- QA scenario
 
*Blockers or Asks:*
None

# Nina

*Yesterday:*
- Updated "Export" screens to include "Launching VM" overlay—possibly need to discuss with Erik, Conner, Mickael, Jen?
- Wrapped Beta files design, reconsiled prior design with Briefcase getting the boot
- Sprint planning
 
*Today:*
- UX Meeting: Source UI funtime!
- Notes things & action items from UX meeting (so many volunteers & participation, woo!)
- Minor/quickie updates to Source UI proto based on meeting feedback (namely including one screen w/ browser multi-file schtick)
- Login Slacking w/ Ms Crevier
- Zeplin reconsiliations
  - Update all screen bits that may be out of date
  - Remove wholly obsolete screens
  - Get more Typography added to text styles section for current Issue
    
*Blockers or Asks:*
- Not urgent, but team resolution around Export experience launch
 