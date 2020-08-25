Participants (alphabetical): Allie, Conor, Erik, Joan, John, Kushal, Mickael
 
# Topics and Call-outs

## SDK cassette generation docs
- https://github.com/freedomofpress/securedrop-sdk/issues/128
- Several issues related to YAML and JSON files. Would like to speak more w/ Kushal about it.
- (Kushal) Docs require significant changes, and process depends on the kind of test. Not all test data is generated in one go. I'll document tomorrow.

## Secure Boot support in SecureDrop Workstation
- https://github.com/freedomofpress/securedrop-workstation/issues/602

## Qubes forum
https://qubes-os.discourse.group/ Plus deeplow shared the Workstation demo =) 
https://qubes-os.discourse.group/t/the-next-generation-of-securedrop-qubes-based/162/1

# Allie
 
*Yesterday:*
(Thursday)
- Meetings: sprint planning, template consolidation planning
- SDK cassette generation investigation: all cassettes cannot be generated at the same time and require different qube setups - seems like right now you can add a new test fairly simply but regenerating cassettes after making an SDK API change requires a long manual process that needs to be documented.
- Requested screensharing hardware for Qubes

*Today:*
- Read/unread scoping
- SDK troubleshooting
- Review updater PR

*Blockers or Asks:*
Cassette generation

# Conor
 
*Yesterday:*
- Sprint planning, audit coordination
 
*Today:*
- Kernel debugging follow-up: need to write up a detailed test plain, then post a candidate rc package to help catch dkms failures
- Pushing an onion out for weblate, will try the friendlier logic that deeplow suggests in https://github.com/freedomofpress/securedrop.org/issues/724 
 
*Blockers or Asks:*
- Mickael, take a final look at that dev RPM PR? =) - may have to wait until Kev is back, per sprint-planning discussion

# Deeplow

Saying hi

# Erik
 
*Yesterday:*
(Thursday)
- Sprint planning and associated follow-up
- SecureDrop & services revenue strategy discussion w/ Harlo's team
- Audit planning

*Today:*
- Read/Unread follow-up discussion & scoping work
- Draft Tails 4.10 bulk comms for tomorrow
- Prep work related to standalone docs repo
- Other technical work on sprint as time permits
 
*Blockers or Asks:*
None

# Joan

*Today:*
- Adding commits to existing docs PR

*Blockers or Asks:*
Review as usual

# John
 
*Yesterday:*
 
*Today:*

- read/unread
- https://github.com/freedomofpress/securedrop/issues/5463
- Review https://github.com/freedomofpress/securedrop/pull/5437
- Qubes 4.1

*Blockers or Asks:*

- None
 
# Kev
PTO
 
# Kushal
 
*Today:*
 * Upgraded cffi and argon2_cffi in development requirements files
    - pushed https://github.com/freedomofpress/securedrop/pull/5458

* Reading through the generic package building logic to figure out where to put the templates
  - PR is at https://github.com/freedomofpress/securedrop/pull/5465

*Tomorrow:*
* SDK docs update
* sprint tasks 

*Blockers or Asks:*
None

# Mickael
 
*Yesterday:*
- Merged https://github.com/freedomofpress/securedrop/pull/5458
- Tried installing Qubes 4.1

*Today:*
- Template consolidation work: Open tickets based on sprint planning discussion (if required) and begin implementation on MIME handling
- Will try another Qubes 4.1 iso

*Blockers or Asks:*
None

# Ro
 
(On leave until September 14)


