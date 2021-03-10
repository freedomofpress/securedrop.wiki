Participants (alphabetical):Conor, Erik, John, Kevin, Kushal, Mickael, Ro
 
# Topics and Call-outs

## 1.8.0

- unattended-upgrades
   - https://github.com/freedomofpress/securedrop/pull/5855

    - Conor put in PR above which should resolve conffiles issue (which caused package not to be upgraded in an unattended manner) and changes apt-daily and apt-daily-upgrade timers. This is based on John's prior work, expanding it to make it honor the value configured via `sdconfig`.


    Kushal has stepped through this, is seeing issue with RC not being actually installed. If we pushed it out with just the conffile fix, it would probably work, but with timer issues.


    Note for testers that reboot may not occur during testing -- flag is dropped every 12 hours and may not exist yet. Also remember that test key must be installed.


    - Conor proposes a parallel spike on reinstating cron-apt. Will create experimental branch today. Other folks will collaborate on Conor's branch.


    - Kev/John continue unattended-upgrades investigation; Mickael available to help if needed


- docs status & final migration testing
  - Work on main migration guide WIP, but the substance of the migration details is in https://github.com/freedomofpress/securedrop-docs/pull/168  

    - Mickael to review Safe Deletion guide: https://github.com/freedomofpress/securedrop-docs/pull/156


- release schedule & comms
  - Release re-scheduled to Thursday

    - Erik to handle tweets/toots


# Allie
 
(PTO)

# Conor
 
*Yesterday:*
- unattended upgrades debugging
- a few docs reviews
 
*Today:*
 
*Blockers or Asks:*
 
# Erik
 
*Yesterday:*
- Docs & release fun; support
 
*Today:*
- ^
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*
 
*Today:*
- Translations are in good shape. Continuing work on unattended-upgrades.
 
*Blockers or Asks:*
 
# Kev
 
*Yesterday:*
 
*Today:*
- unattended-upgrades focus
 
*Blockers or Asks:*
 
# Kushal
 
*Today:*
* QA of https://github.com/freedomofpress/securedrop/pull/5855
 
*Tomorrow:*
 * QA as required
 * Slides for FOSSASIA talk on 13thj
*Blockers or Asks:*
* None
 
# Mickael
 
*Yesterday:*
- unattended upgrades review
- issue 41 review

*Today:*
- more issue 41 when the branch is updated
- help with 1.8.0 as required
- review safe delete docs

*Blockers or Asks:*
-  none
# Nina
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Ro
 
*Yesterday:*
- Docs, support

*Today:*
- Docs
 
*Blockers or Asks:*