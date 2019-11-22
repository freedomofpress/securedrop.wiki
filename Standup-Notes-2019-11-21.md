Participants (alphabetical): Allie, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro

# Topics and Call-outs

Release update
- RC1 debs are up
- Test plan: https://github.com/freedomofpress/securedrop/wiki/1.2.0-Test-plan
- QA matrix: https://docs.google.com/spreadsheets/d/1oelFHcB8YGXl6i0pr9P6Q5fOcG8Vsekxcqd_LSw8v8k/edit#gid=0

SecureDrop Workstation Debian Buster transition status check-in
- Anyone building via `make all` will now get Stretch && Buster templates
- Client/export packaging done -- securedrop-proxy is next (maybe Jen/Allie will collaborate)
- We will have Stretch/Buster template coexist for the time being, since we may have similar migrations in prod

UX meeting returns this week. Agenda includes: Nina's neat Qubes design proposals

Docs i18n discussion
- It's possible to import RTD docs as POs into Weblate, see https://weblate.org/en/news/archive/translating-sphinx-documentation/
- Investigatory spike to be considered in future sprint to see if this is a viable option for SecureDrop docs
- Some discussion about whether Journalist/Source guide should live on SecureDrop.org -- downside: the site also doesn't have technical support for translations yet.

# Allie

*Yesterday:*

*Today:*
- Build securedrop-proxy (collab w/ Jen)
- May pick printer pre-flight checks back up

*Blockers or Asks:*
None

# Erik

*Yesterday:*
- Sprint planning and associated follow-up
- Draft PR for updating two-factor related language (addressing translator concern): https://github.com/freedomofpress/securedrop/pull/5014

*Today:*
- Finish up above PR, if language looks good
- Grant reporting, hiring, & other non-SD work
- Take a pass through https://github.com/freedomofpress/securedrop/pull/5012

*Blockers or Asks:*
Quick sanity check on PR #5014

# Jen

*Yesterday:*

- deputy RM duties (I just reviewed test plan/changelog, kev is doing all the hard work :innocent:), built debs
- worked on build logic for buster packages, now merged for securedrop-client thanks kushal!

*Today:*

- made securedrop-export buster changes this morning
- gonna pair w/ allie on securedrop-proxy and review
- got some meetings this afternoon
- I was thinking of working on the export front next - that and/or first pass of QA on VMs
- Re-review https://github.com/freedomofpress/securedrop/pull/5001

*Blockers or Asks:*

- none

# John

*Yesterday:*

- some small LM tasks
- qubes usb

*Today:*

- reviewing/adding to 2FA terminology changes
- qubes usb

*Blockers or Asks:*

# Kev

*Yesterday:*
- Changelog, test plan & other associated release docs

*Today:*
- Go through test plan on prod VMs
- Encountered issue with docs referring to old virtualenvs, will add tiny PR to fix
- Will poke at Ro's docs PRs

*Blockers or Asks:*
None

# Kushal
 
*Today:*

 - Reviewed Buster-related PRs
 - Managed to destroy the PR branch by force push via git, thank you jen to reset pr review/merge and redo the pr
 - Updated the PR for https://github.com/freedomofpress/securedrop-client/pull/616 (CI for buster and stretch for securedrop-client), needs more work
 - Reviewed and merged https://github.com/freedomofpress/securedrop-dev-packages-lfs/pull/24
 - Reviewed and merged https://github.com/freedomofpress/securedrop-dev-packages-lfs/pull/26

*Tomorrow:*
- Review https://github.com/freedomofpress/securedrop-debian-packaging/pull/96
- QA on VMs
 
*Blockers or Asks:*
NOne

# Mickael
 
*Yesterday:*
 - reviewed https://github.com/freedomofpress/securedrop-workstation/issues/344
 - work on buster update ( https://github.com/freedomofpress/securedrop-workstation/issues/345 )
 - reviewed/merged rc1 debs https://github.com/freedomofpress/securedrop-dev-packages-lfs/pull/25

*Today:*
- Review sig update PR https://github.com/freedomofpress/securedrop-workstation-dev-rpm-packages-lfs/pull/3
- more buster work on https://github.com/freedomofpress/securedrop-workstation/issues/345
    
*Blockers or Asks:*
None

# Nina

*Yesterday:*
 
*Today:*
- UX mtg, Qubes UX discussions
- Export messaging review
- Non-SD design work (fundraising)

*Blockers or Asks:*
- New dev volunteer on #5009 cd use attention from a dev person (I gave a UX greeting)
 
# Ro

*Yesterday:*

*Today:*
- DST coordination
- Docs and support follow-up    
*Blockers or Asks:*
None