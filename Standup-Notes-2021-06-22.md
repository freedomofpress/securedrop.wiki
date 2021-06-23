 
Participants (alphabetical): Allie, Cory, Erik, John, Kevin, Kushal

# Topics and Call-outs

## 2.0.0
- haveged issue
- RC4 is ready for final testing, if no issues, we should be ready to proceed to final version
- Would be good to see both install and upgrade covered due to changes to preinst. Do not need acceptance testing or code changes - just verifying that installation and upgrades work. Kev will add test case for haveged fixes.

    - Allie/Kev will take upgrade scenario

    - John will take fresh install scenario

- Kushal + friend were able to reinstate Hindi support

## 2.0.1
- Will GUI updater work for <2.0.0 - >2.0.0 updates after signing key expiry?

    - Further testing required

    - Could cut a 2.0.1 tag

    - Would cut debs pro forma, but likely from same commit as 2.0.0


## Next sprint plan
- Stay in Kanban mode until 7/1
- Finish up Safe Deletion, key rotation, in progress work (including Cory's first round of a11y fixes)

# Allie
 
*Yesterday:*
- Finished review of dual-signature SDW PR and merged
- SD QA (trying to repro unattended upgrades issue)
- Worked with Jen for Senior Security Engineer assignment fun

*Today:*
- Test clean prod install of SDW
- rc4 upgrade scenario testing
- Make Senior Security Engineer assignment CSRF change

*Blockers or Asks:*
- None

# Conor

(Time off)

# Cory
 
*Yesterday:* (Thursday)
1. securedrop#5996: discussion/testing/revisions based on community follow-up
2. Rust learning time

*Today:*
1. cont. based on Kev's review (thanks!)
3. Front-loading this week's learning time in preparation for tomorrow's #sd-e2ee-wg meeting
4. stretch: securedrop#5985: Start revisions of status-indicator IMG ALTs

*Blockers or Asks:*
- securedrop-client#239: Review approach at John's convenience
 
# Erik
 
*Yesterday:*
- Hiring/contracts work; ad hoc phone screen with a potential candidate
- Some light SD retreat planning
- Review a proprietary compensation survey product we may want to utilize
 
*Today:*
- Cont'd 2.0.0 support as needed
- More hiring/contracts work; recruiting chat w/ D a v i d
- More discussion of Electric Embers alternatives @ Infra Sync
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- haveged stuff
 
*Today:*

- check haveged in fresh install
- translation merge
- safe deletion (sdk tests, addressing review feedback)
 
*Blockers or Asks:*

- none
 
# Kev
 
*Yesterday:*
-  haveged issue

*Today:*
- Cutting RC4
- Work related to signing keys
- QA
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * release related reviews
 * Started reviewing/thinking on https://github.com/freedomofpress/securedrop/pull/5988
 * Hindi translation and review

*Tomorrow:*
- Reviews/QA as needed
 
*Blockers or Asks:*
None
