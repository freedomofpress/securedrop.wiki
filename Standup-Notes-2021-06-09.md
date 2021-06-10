Participants (alphabetical): Allie, Conor, Cory, Erik, John, Kevin, Kushal, Ro

# Top priorities

1) Land Safe Deletion support for SecureDrop Client and associated SDK changes
2) Land remaining release blockers for SecureDrop 2.0.0 and begin QA
3) Organize knowledge-shares focused on:
- CI improvement opportunities (collaboration w/ infra)
- SecureDrop Workstation provisioning logic

# Topics and Call-outs

## 2.0.0 update
- Goal is to get RC1 candidate / test plan up today
- We originally planned to only include new key in keyring for this release, but decided to defer that to 2.1.0 (draft PR here: https://github.com/freedomofpress/securedrop/pull/5979)
- String change backport still pending, otherwise we're good on translations
- Kushal will be LM, John Deputy LM, for remainder of release

## Disposable VM breakage / hotfix
- https://github.com/freedomofpress/securedrop-workstation/pull/708 further improves Salt logic
- Allie will re-test with Conor's follow-up commit & test concurrency
- Aiming to release hotfix no later than tomorrow

# Allie
 
*Yesterday:*
- Reviewed Gonzalo's other client PR: https://github.com/freedomofpress/securedrop-client/pull/1262
- Took a look at https://github.com/freedomofpress/securedrop-workstation-docs/pull/81
- Troubleshooting 705 issue
- Troubleshooting export locking issues

*Today:*
- Support call, debug and test 705 fix
- Focus on hot fix release
- Continue on export fix
- Safe delete with John if needed

*Blockers or Asks:*
- None

# Conor
 
*Yesterday:*
- Investigating https://github.com/freedomofpress/securedrop-workstation/issues/705
- Prepared a hotfix for review
 
*Today:*
- Suggesting prod release of hotfix for DispVM breakage
- Support call w/ Allie, discussing Workstation with pilot org
 
*Blockers or Asks:*
- Allie, please review https://github.com/freedomofpress/securedrop-workstation/pull/708

# Cory
 
*Yesterday:*
1. Familiarizing myself with previous and current sprints' top priorities
2. Initial research into i18n/l10n approach for securedrop-client#239

*Today:*
2. continued
3. Digital Security 101

*Blockers or Asks:*  (none)
 
# Erik
 
*Yesterday:*
- Hiring/contract fun
- Troubleshooting dispvm issue https://github.com/freedomofpress/securedrop-workstation/issues/705
 
*Today:*
- More contract/hiring fun
- SD backlog grooming & mid-sprint check-in
- Support call

*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- safe deletion tests
 
*Today:*

- LM: updating Weblate, announcements
- still safe deletion tests
 
*Blockers or Asks:*

- Allie: have some questions about Qt testing
 
# Kev
 
*Yesterday:*
-  Mtgs
- Keyring rotation prep for 2.0.0

*Today:*
- Changelog for 2.0.0
- merging translation PR for John
- RM duties
- mtgs
 
*Blockers or Asks:*
None right now, may poke for changelog review
 
# Kushal
 
*Today:*
 - ✅ Finished review and merged https://github.com/freedomofpress/securedrop/pull/5909
- ✅ Reviewed and merged https://github.com/freedomofpress/securedrop/pull/5977

*Tomorrow:*
 - As required
*Blockers or Asks:*
 * None

# Nina

(Out sick)
 
# Ro
 
*Yesterday:*
 - support comms, DST comms
 - https://github.com/freedomofpress/securedrop-workstation-docs/pull/81 ready for re-review

*Today:*
 - support call + followup
 - icinga cleanup
 - shorter hours
*Blockers or Asks:*
 - none
    