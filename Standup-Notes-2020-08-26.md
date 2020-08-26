Participants (alphabetical): Conor, Erik, Joan, John, Kushal, Mickael
 
# Topics and Call-outs

## Kernel update
https://github.com/freedomofpress/securedrop-debian-packaging/pull/189

Conor/Erik to do debugging today.

## UEFI SecureBoot
https://github.com/freedomofpress/securedrop-workstation/issues/602

(Mickael) We'd like to better understand the timeframe of Qubes adoption
(Trammell) Upstream on Xen, it will probably not be merged as a "SecureBoot feature" as SB guarantees may be bypassed depending on other Xen config. From their perspective, "Look, you can boot a unified image" is an easier merge for them. 
See https://github.com/osresearch/xen/commit/765f0feecc1e1ceed206ccd310941bef8eed822c
If this hits the Xen mainline, it's possible for Qubes users to support SecureBoot on their platform.

## Cassette generation for SDK
https://github.com/freedomofpress/securedrop-sdk/issues/128

# Allie

PTO
 
# Conor
 
*Yesterday:*
- Opened draft PRs for kernel debugging: https://github.com/freedomofpress/securedrop-debian-packaging/pull/189 & https://github.com/freedomofpress/securedrop-workstation/pull/604
 
*Today:*
- Writing test plan for kernel metapackage changes.
 
*Blockers or Asks:*
- None
 
# Erik
 
*Yesterday:*
- Fleshed out acceptance criteria for seen/unseen w/ Allie & Mickael:  https://github.com/freedomofpress/securedrop-client/issues/187
- Set up alpha docs mirror of SD repo
- Repro'd bug in user deletion on SD Client https://github.com/freedomofpress/securedrop-client/issues/1143

*Today:*
- After meetings, potentially more work on docs mirror
- Kernel testing

*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- Meetings
- Qubes 4.1 
 
*Today:*

- Qubes 4.1

*Blockers or Asks:*

- Qubes 4.1 installer, restore :^)

# Joan
 
- Added commits to docs PR
- Started investigating git history filter options

*Blockers or Asks:*
None
 
# Kev
PTO
 
# Kushal
 
*Today:*
 * Updated Focal packaging PR based on Conor's feedback https://github.com/freedomofpress/securedrop/pull/5465/
 * Filed for https://github.com/freedomofpress/securedrop/issues/5468 make staging-focal
 * Started https://github.com/freedomofpress/securedrop-sdk/issues/128
   - most probably I will have write more docs even based on the type/style of the individual tests so that we can remember what to do next time

*Tomorrow:*
 * https://github.com/freedomofpress/securedrop-sdk/issues/128
 * anything else comes in 
*Blockers or Asks:*
* None

# Mickael
 
*Yesterday:*
- Meetings, including awesome threat modeling session for per-journalist seen/unseen
- Opened a ticket to keep tracking deleted journalists, feedback welcome: 

*Today:*
- Take a pass through builder-focal (focus on apparmor profile)
- Template consolidation work
- Review conor's kernel metapackage changes?

*Blockers or Asks:*
None

# Ro
 
(On leave until September 14)
