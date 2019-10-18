Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Ro

# Topics and Call-outs

Release update: 
    
    - We now have 1.1.0-rc3 packages
    - Major issue fixed: Python3 virtualenv fix for Debian Buster (if previously generated in Tails3). #4914 (also #4920, fixed this morning)
    - Need to discuss if we should push the ossec upstream debian packages to our repo or not.
        - Proposed policy: do not clobber OSSEC upstream .debs in our repo
        - Jen to update RM guide, Conor to update GDoc for apt server update
    - Erin reports Slovak reviewer ready to go. May in fact make it into 1.1.0.

# Allie

*Yesterday:*
- Coworking day with Nina and Erik

    - Need to follow-up with Mickael about our idea to start checking for the raw device /dev/sda vs /dev/sda1 when checking that the device is plugged in and then later when doing luks decryption


*Today:*
- Review: 
    https://github.com/freedomofpress/securedrop-client/pull/563
    https://github.com/freedomofpress/securedrop-client/pull/568
    https://github.com/freedomofpress/securedrop-client/pull/569
- Address PR comments:
    https://github.com/freedomofpress/securedrop-client/pull/567
    https://github.com/freedomofpress/securedrop-client/pull/566

*Blockers or Asks:*
- None

# Conor

*Yesterday:*
- SD backend release procedure GDoc, will share w/ Jen and Mickael

*Today:*
- Non SD tasks (hiring etc.)

*Blockers or Asks:*
None

# Erik

*Yesterday:*
- Co-working day w/ Nina and Allie; small UX tweaks & polish issues, deep dive into USB export and packaging

*Today:*
- Tails 4 testing
- Write Tails upgrade guide
- Address review of source guide PR

*Blockers or Asks:*
None

# Jen

*Yesterday:*

- caught up on reviewing of securedrop-client
- marked https://github.com/freedomofpress/securedrop-client/pull/563 ready for review
- found an interesting bug while testing in qubes: https://github.com/freedomofpress/securedrop-client/issues/575
- minor off sprint test/ci improvements (speeding up securedrop-client test suite, buster / py 3.7 testing)

*Today:*

- some other minor CI improvements in securedrop-proxy (buster / py 3.7 testing)
- started https://github.com/freedomofpress/securedrop-client/issues/294
- standing by to re-review anything as needed or help with 1.1.0 as needed
- as more information is provided about this gpg issue will jump in
- update RM guide
- will review infra github updates

*Blockers or Asks:*

- none

# John

*Yesterday:*

- Both fixing and breaking securedrop-admin (such talent. much wow)

*Today:*

- Finished QA matrix tasks
- Moving on to workstation tickets

*Blockers or Asks:*

# Kev

At onsite

# Kushal
 
*Today:*

- Review of the https://github.com/freedomofpress/securedrop/pull/4914 
- QA of the random gpg error
- rc3 bump for release

 
*Tomorrow:*

- Rest of QA for release
 
*Blockers or Asks:*

- None


# Mickael
 
*Yesterday:*
 - securedrop-export refactor/improvements
 - tails venv fix + rc3
*Today:*
RC4

*Blockers or Asks:*
 
# Ro

*Yesterday:*
- support tasks, sync with Ryan on quote/invoicing responsibilities
- emailing final few quotes out
- Support sync+correspondence with a priority client
- upgrading to Tails 4.0-rc1 & SD develop
 
*Today:*
- 3 (!) digisec intake calls with Harlo
- Tails docs continued
- 1:1 with Erik later
    
*Blockers or Asks:*

- none :) 