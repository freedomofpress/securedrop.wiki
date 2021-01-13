Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

## v3 issue
- Fix merged in Tor 0.4.5+ https://gitlab.torproject.org/tpo/core/tor/-/issues/40237
- Does Tor Browser / do Tor relays need to be updated?

    - Informal advice from Tor: updates to clients/servers will be required, but network should be relatively stable for now

    - (Mickael) If there is a release during the QA period, we should pull it in, otherwise we can release OOB

    - (Conor) We may even want to accelerate releasing Tor package


## 1.7.0
Tracking issue: https://github.com/freedomofpress/securedrop/issues/5689
- Changelog ready for review
- Chinese PR is only 1.7.0 PR still pending: https://github.com/freedomofpress/securedrop/pull/5697

    - Conor will do final visual review, focusing on thousands separator / file size display

- Kev will review changelog and start on test plan today

## Backlog grooming sessions

- Will be rescheduled to Monday - aiming for after standup, but keeping a lunch break
 - no pref here (Allie)
 - at least 30m after standup (Kev)

## Cross-team support sync
Cancelled for today

# Allie
 
*Yesterday:*
- Release Manager duties for 1.7.0 release
- Opened RM docs PR: https://github.com/freedomofpress/securedrop-docs/pull/130
- Scalability in the client; debugging fitted text issue

*Today:*
- Release first rc for 1.7.0 QA
- Scalability in the client; debugging fitted text issue

*Blockers or Asks:*
- Would appreciate someone to rubber duck fitted text issue
 
# Conor
 
*Yesterday:*
- Merged SSH controlpersist PR (already approved)
- Kernel research, have working reproducible builds - https://github.com/conorsch/kernel-builder/pull/6
 
*Today:*
- Chinese language PR - https://github.com/freedomofpress/securedrop/pull/5697
- HTTPSE ruleset additions, two (2)
- Cleaning up wheels packaging PR, specifically the CI tests https://github.com/freedomofpress/securedrop-debian-packaging/pull/213
- Adding historical SD patches to 5.x kernel build (without patches, builds fine)


*Blockers or Asks:*
- None 
 
# Erik
 
*Yesterday:*
- docs review
- sd-devices issue
 
*Today:*
- PEO, accounting fun
- More docs review & other work on sprint
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- filed simplified Chinese PR
- worked on client path fix
- worked on qubes testinfra
 
*Today:*

- merged OSSEC v2 warning PR
- client
- testinfra
 
*Blockers or Asks:*
- Allie, happy to chat w/ you about client scaling issue
 
# Kev
 
*Yesterday:*
- Docs

*Today:*
- Reviewed and merged screenshot updates
- Cont'd docs work; support tasks
- Changelog review & test plan
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 
* Worked on https://github.com/freedomofpress/securedrop-debian-packaging/pull/213 
  - CI is green but bad temporary commit (bad idea), discussed with conor on next steps
* Reviewed https://github.com/freedomofpress/securedrop/pull/5697 (addition of Chinese language)
*Tomorrow:*

 * review and tasks
*Blockers or Asks:*
 * None

# Mickael

*Yesterday:*
 - Prep for securedrop talk tomorrow
*Today:*
 - More talk prep
 - Deputy RM tasks/ httpse updates if needed
*Blockers or Asks:*
None
 
# Ro
 
*Yesterday:*
- Support comms
- some time on v3 migration testing scenarios

*Today:*
- comms, couple support issues
- small amount of testing v3 onions issue
- will move on to qubes staging env work til Tor v3 onions situation is clearer, or follow up on Icinga info from Keturah
- httpse ruleset updates

*Blockers or Asks:*
- none    