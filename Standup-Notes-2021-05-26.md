Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal,  Nina, Ro

# Top priorities

1. Safe Deletion: Land first iteration PR with minimal UX; land API for change for 2.0.0

2. Keyring update: Deliver keyring update (round 1) to SecureDrop Workstation users 

3. Prep for 2.0.0: Complete release blockers for SD 2.0.0

# Topics and Call-outs

## SecureDrop Workstation RPM release

Release is pending further work on:
- Additional fedora-32/fedora-33 migration testing
- Uploading signed test artifact to yum-test to test key rotation story
- (Optional) Testing dual key setup in repository configuration

    - Testing one variable at a time, once we confirm the basic verification logic works, we'll look at adding more than one key

- Pre-release QA

# Allie
 
*Yesterday:*
- Reviewed https://github.com/freedomofpress/securedrop-workstation/pull/700

*Today:*
 
*Blockers or Asks:*
 
# Conor
 
*Yesterday:*
- HTTPSE rotation planning
 
*Today:*
- Key rotation ceremonies with Kev
- Review domU keyring PR by Kev
- Stretch goal: sign RPM on yum-test with new key

*Blockers or Asks:*
- Kev, see you soon =)
 
# Erik
 
*Yesterday:*
- Support HTTPSE rotation planning 
- Work w/ Allie & Conor on testing key rotation in dom0
- Infra planning for email migration
- SecEng hiring kick-off
 
*Today:*
- Support SecEng posting as needed
- 1:1s
- UX catch-up w/ Nina & Allie
- Docs backlog if time allows

*Blockers or Asks:*
None

# John
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Kev
 
*Yesterday:*

    - meetings (HTTPSE rotation, hiring, Qubes h/w chat, 1-1s)

    - installed SDW and finalized test plan for securedrop-keyring update: https://github.com/freedomofpress/securedrop-debian-packaging/pull/250

 
*Today:*

    - support tasks (morning)

    - approved https://github.com/freedomofpress/securedrop/pull/5957

    - soft reroll prep session.

 
*Blockers or Asks:*

    - none

 
# Kushal
 
*Today:*
 * Tried to figure out fedora-33 installation on Qubes
  - at first a faulty mirror caused failure and then it worked
 * Started rust installation steps (with input from upstream) and then powercut
*Tomorrow:*
 * Finish off the rust installation work
*Blockers or Asks:*
 * None


