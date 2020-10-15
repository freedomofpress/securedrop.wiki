Participants (alphabetical): Allie, Erik, John, Kevin, Kushal, Mickael
 
# Topics and Call-outs

## TBB breakage

https://github.com/freedomofpress/securedrop/pull/5578
- Kev poking at functional test failures

## dom0 test breakage
Background: https://github.com/freedomofpress/securedrop-workstation/issues/621
- Mickael will move aa-enforce logic to postinst

## NUC8 debrief
Background: https://github.com/freedomofpress/securedrop/issues/5304#issuecomment-708060920

## Template consolidation review
- Config to private volume: https://github.com/freedomofpress/securedrop-proxy/pull/79
- Whonix cleanup: https://github.com/freedomofpress/securedrop-workstation/pull/618 - John will review


# Allie
 
*Yesterday:*
- Reviewed some SDK/client PRs
- Worked on SDK Seen tests/cassettes

*Today:*
- Continue to work on Seen/Unseen

*Blockers or Asks:*
- Am available to review TBB issue

# Conor

[doing SD tech demo]
 
# Erik
 
*Yesterday:*
- Sprint prep
- Salt fix for sd-whonix PR
- Poke briefly at new test failures in dom0

*Today:*
- Cont'd sprint prep
- Get Onion Name comms ready for tomorrow
- Technical work as time allows (e.g., dom0 test fixes)

*Blockers or Asks:*
None

# John
 
*Yesterday:*
- finishing #5567
- looking into securedrop-client#1139 (CI dialog test flakiness)
- reviews

*Today:*

- reviews (whonix cleanup, type annotation, etc.)

*Blockers or Asks:*

- if anyone has time to review https://github.com/freedomofpress/securedrop/pull/5556, it fixes a couple of Focal issues

# Kev
 
*Yesterday:*
- NUC8 issue

*Today:*
- Reviewed PR related to dual Python versions in testinfra
- Looking at functional test failures
- securedrop-log/Whonix changes review
- If time allows, help with PR backlog, starting with https://github.com/freedomofpress/securedrop/pull/5556

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Reviewed and merged https://github.com/freedomofpress/securedrop/pull/5574
  - screenshot is the review comment
* https://github.com/freedomofpress/securedrop/pull/5529 (testinfra fixes for dual distro) commented, thank you kev for the review+merge.
* Reviewed and merged https://github.com/freedomofpress/securedrop/pull/5531
* Added new issue: Can not delete source keys in Focal https://github.com/freedomofpress/securedrop/issues/5579
* Looking into #5544 to figure out how to split and meeting with Mickael

*Tomorrow:*
 * #5544 split, promoting Makefile changes/Docker container to ready, and start new PR for dependency changes & updates

*Blockers or Asks:*
None

# Mickael
 
*Yesterday:*
- Ran through clean and upgrade testing of template consolidation, upgrade process went smoothly
- errors w/ Apparmor as identified by Erik
- merged badge PR
- TBB issue/pr (tests failing)
- review translation pluralization PR
*Today:*
- re-review translation pluralization PR
- fix apparmor in client (via postint)

*Blockers or Asks:*
- template-consolidation channel on apt-test tracks tempalte consolidation branch for testing?

# Ro

[doing SD tech demo]