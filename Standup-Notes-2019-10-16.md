Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Mickael, Ro

# Topics and Call-outs

Release update
- Two issues discovered yesterday: 

  - GPG error in the application (no repro yet). Need more coordination w/ Kushal to attempt to get to the root cause.

  - Tails 3.16 -> securedrop update -> Tails 4 -> virtualenv broken. Fix would require admin to run `securedrop-admin setup` after moving to Tails 4. Need to discuss where in code we want to run venv cleanup code.

securedrop-admin issue

# Allie

*Yesterday:*
- Fixing download timeout issue
- 1 other client PR

*Today:*
- Client review w/ Nina & Erik, will pull in ticket for wording/UX re: export flow
- Review Jen's ci PR: https://github.com/freedomofpress/securedrop-client/pull/568

*Blockers or Asks:*
None

# Conor

*Yesterday:*
- Half-day, no SD progress

*Today:*
- Documenting apt server release procedures, will pass to team for comments
- May help w/ Tails issues if needed EOD

*Blockers or Asks:*
- Mickael: enabling valid-until on apt-test for rcs?

# Erik

*Yesterday:*
- Pre-release comms
- Support
- Hiring

*Today:*
- Client co-working w/ Allie and Nina, touching base on UX priorities & export workflow

*Blockers or Asks:*
None

# Jen

*Yesterday:*

- reviewed one securedrop-client PR will hopefully get to more today
- got CI passing on the PR i was working on (CI issues yesterday were just due to circle CI sadness), now just to test all is well in qubes
- didn't actually get to qubes testing but reinstalled qubes for testing purposes (my workstation was borked by the updater, well to be fair me canceling the updater!), now waiting on make all
- dug a bit on the gpg error from 1.1.0-rc2
- while i was sitting around waiting for qubes install made a PR fixing the tests on buster for securedrop-client and adding a ci job testing aforementioned

*Today:*

- finishing rebuilding my workstation so i can get testing
- more securedrop-client review
- 1.1.0 testing as needed

*Blockers or Asks:*

- none

# John

*Yesterday:*

- QA

*Today:*

- Localization comms
- QA
- Hopefully getting to the USB/printer workstation tickets

*Blockers or Asks:*

- Don't think Slovak is going to make it into 1.1.0; haven't heard from the candidate reviewer.

# Kev

On-site

# Kushal
 
Went to bed

# Mickael
 
*Yesterday:*
- Focused on QA
 
*Today:*
- Tails 3->4 virtualenv investigation
    
*Blockers or Asks:*
None


# Ro

*Yesterday:*
- Support tasks, clearing through contact backlog
 
*Today:*
- Documenting Tails 4 changes

*Blockers or Asks:*
Wrestling a bit with instance setup