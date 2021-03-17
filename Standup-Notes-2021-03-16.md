Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Mickael

# Topics and Call-outs

## CI Slack integration update
- Enabled now for securedrop, securedrop-client, securedrop-debian-packaging, securedrop-docs (all of which have nightly/weekly jobs)
- Can add/remove repos as needed
  - Old grsec build repo should be "archived": https://github.com/freedomofpress/ansible-role-grsecurity-build/
  - New grsec build repo is https://github.com/freedomofpress/kernel-builder

## Changelog automation
- Request: Please make sure that PR titles for repos with changelogs correspond to a potential future changelog entry

## Vulnerabilities triage
- Kev point for a couple weeks (confirmed account works)

## Client/Export releases
- Tentatively good for releasing today, pending final tweaks

## CODEOWNERS
- Add SD maintainers to CODEOWNERS file for now

# Allie
 
*Yesterday:*
- Reviewed John's docs PR on translations
- Responded to Mickael review on client/export

*Today:*
- Reviewing pyaml PRs after standup
- Respond to Mickael review on client/export
- Workstation component release day!

*Blockers or Asks:*
- None

# Conor
 
*Yesterday:*
- Workstation review
- Built upgrade boxes for 1.8.0
 
*Today:*
- Talk prep, Workstation presentation at LibrePlanet this weekend
- Standing by to assist with Workstation release mechanics
 
*Blockers or Asks:*
- None
 
# Erik
 
*Yesterday:*
- NUC10 testinfra/meltdown tests, all looking good
- Docs PRs

    - Logo backup https://github.com/freedomofpress/securedrop-docs/pull/181 <- Kev will poke

    - Screenshot update for network config https://github.com/freedomofpress/securedrop-docs/pull/180

    - Tiny linkfix https://github.com/freedomofpress/securedrop-docs/pull/179


*Today:*
- NUC10 docs if no concerns
- Client/Export release support as needed (available after 2PM PDT)
 
*Blockers or Asks:*
None

# John
 
*Yesterday:*
 
*Today:*

- second small performance PR
- opening up NUC10 for Ro
- lm docs feedback
- qubes prod write-up
- #5755
 
*Blockers or Asks:*

- Has anyone already checked NUC10 hardware (wifi leads)?
 
# Kev
 
*Yesterday:*
- support call in the evening, support call this morning
 
*Today:*
- support call in the evening
- will take a swing at #5868 (ansible fix not docs) if nobody else has grabbed it
- failing that, #5871 (check for Secure Boot) if folks think its worthwhile
 
*Blockers or Asks:*
None
 
# Kushal
Time off
 
# Mickael
 
*Yesterday:*
- reviewed/merged 1.8.0 changelog backports
- client/export review
- audit messaging

*Today:*
- reviewing upgrade boxes in the background
- client/export qa/release

*Blockers or Asks:*
- none 
 
# Ro
 
(Skipping standup)