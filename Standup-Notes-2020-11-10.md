Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Mickael, Nina, Ro
 
# Topics and Call-outs

- cryptography stopped working with openssl 1.0.2 on Xenial staging ... but works in dev container. looking today, if anyone else has time to look, would appreciate it.

    - Mickael will atempt to reproduce


## Holiday reminder

Tomorrow: US holiday (Veteran's Day)

## SecureDrop Workstation release debrief

Kev/Mickael tested Allie's fix to SecureDrop Client DB migration and proceeded with release. All good, pushed new tags and released SecureDrop Workstation components. 

Realized late that the cron job for the RPM was hourly. Based on limited comms, the update has worked well, with one person not seeing the 0.5.0 package until a reboot.

## Audit prep
- Kev will do 4.0.4 testing today
- Erik to recommend to download 4.0.3 ASAP, to avoid version issues

# Allie
 
*Yesterday:*
(PTO)

*Today:*
- Review backport: https://github.com/freedomofpress/securedrop-client/pull/1188
- Work on Source Widget UI: https://github.com/freedomofpress/securedrop-client/issues/1174
- Ready to respond to any comments that come in if someone reviews Seen/Unseen: https://github.com/freedomofpress/securedrop-client/pull/1165
- Review securedrop PRs in between tasks

*Blockers or Asks:*
- Someone with a mac to review mac requirements https://github.com/freedomofpress/securedrop-client/pull/1183

    - Kev can review


# Conor
 
*Yesterday:*
- PTO
 
*Today:*
- F32 upgrade ticket https://github.com/freedomofpress/securedrop-workstation/issues/627
- Reproducing upgrade behavior to 0.5.0 (see support comms)
 
*Blockers or Asks:*
- Any final tasks for 0.5.0 release? https://github.com/freedomofpress/securedrop-workstation/issues/624
 
# Erik
 
*Yesterday:*
- SecureDrop Workstation release support
- Non-SD work

*Today:*
- Setup comms w/ auditors
- Sprint prep for Thursday
- Technical work as time permits

*Blockers or Asks:*
None

# John
 
*Yesterday:*

- qa_loader/create-dev-data/seen conglomerate
 
*Today:*

- derailed by cryptography breakage in staging, which doesn't happen in dev
- hopefully finishing data loader
- meetings

*Blockers or Asks:*

- see above

# Kev
 
*Yesterday:*
- QA and release
- Docs for qubes salt connector package

*Today:*
- Qubes 4.0.4 testing
- Review #1138

*Blockers or Asks:*
None
 
# Kushal

Time off

# Mickael
 
*Yesterday:*
- released workstation 0.5.0
- audit prep
- talk prep
- Backported 0.3.0 release fix: https://github.com/freedomofpress/securedrop-client/pull/1188
*Today:*
- reproduce cryptography error in xenial staging
- https://github.com/freedomofpress/securedrop/pull/5619
- review seen/unseen

*Blockers or Asks:*
None

# nina
 
*Yesterday:*
- Troubleshooting issues w/ my Mac... :(

*Today:*
- Debugging + extending prototype to align w/ JS & Non-JS user espectations
- Review recruiting things w/ Erik

*Blockers or Asks:*
- Nope

# Ro
 
*Yesterday:*
- Meetings
- Support comms
- DST standup + IR debrief meeting

*Today:*
- Support comms
- Quote prep
- Available as needed for Xenial/crypto issue repro--please ping if needed
- Else, finishing sprint tasks 

*Blockers or Asks:*
- none