
Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Ro
 
# Topics and Call-outs

## SecureDrop Workstation 0.5.0 Release

Release ticket: https://github.com/freedomofpress/securedrop-workstation/issues/624
QA matrix: https://docs.google.com/spreadsheets/d/1yrppdSQ8mQS6kW9ZnZI_h9A2_haMjzAPKOSYhgAby6M/edit#gid=1369125213

- Logging setup issue for fresh installs
  - Root cause: Logging configuration files was installed in AppVMs, not required templates
  - Remediation: Install logging configuration in templates, https://github.com/freedomofpress/securedrop-workstation/pull/632

- MIME type test failures in dom0. Failures were isolated to sd-devices and sd-viewer dispvm templates.

    - Root cause: During provisioning, these VMs were powered on before their templates and were out of sync.

    - Remediation: To get tests passing, shut down TemplateVMs and restart AppVMs. For proper remediation, may want to optimize updater shutdown behavior.

    -> File post-release issue to improve restart logic in updater


QA obligations today
- Conor to do fresh install, Kev to do happy path upgrade

Release timetable and comms
- Aiming to release tomorrow if no major issues discovered today, will check in at 4PM EST

## Stale issues bot proposal

(Joan) In past issues, there have been a few issues where some work remains to be completed. Would it be useful to have a bot that reminds folks that an issue is still open after 90 days?

(Kushal) Not sure

(Conor) We do have a lot of really old issues that aren't likely to get closed anytime soon. For other repos issues are a lot more fresh. Maybe worth trying elsewhere.

(Allie) Might be nice to have it on SD for newer issues? Could issues be tagged so the bot doesn't comment on them?

(Kev) I think it's a cool idea as it would surface them -- if we have shelved things, it'll bump them for discussion.

(Joan) Do you think it should be across board

(Erik) A bit worried about noise level it would introduce with limited value

(Ro) Docs repo not a bad place to try it

## Tech mtg topics

# Allie
 
*Yesterday:*
- wrote many, many tests and discovered and fixed a couple of issues with seen pr - so close to 100% but down to the hardest parts of the code to test
- reviewed john's pr to upgrade a dependency and unblock other prs
- continued review on file-not-found pr

*Today:*
- continue writing tests
- around for QA if needed
- respond to kushal's review on migration pr
- review https://github.com/freedomofpress/securedrop-client/pull/1183
- create a discussion issue around file-not-found errors to supplement https://github.com/freedomofpress/securedrop-client/issues/1182 and https://github.com/freedomofpress/securedrop-client/issues/1173

*Blockers or Asks:*
- none

# Conor
 
*Yesterday:*
- testing logging fixes for SDW 0.5.0
 
*Today:*
- publishing 0.5.0-rc3
- fresh install QA of rc3
 
*Blockers or Asks:*
- Kev, will ping you for review on the rc3 package shortlyd
 
# Erik
 
*Yesterday:*
- Final bits of QA
- Docs review
- UXFund proposal finishing touches
- Watching Buffy & playing FTL til midnight

*Today:*
- Submit UXFund proposal
- QA and release comms as needed
 
*Blockers or Asks:*
None

# Joan
Working through several docs issues
 
# John
 
*Yesterday:*

- reviews
- non-SD meetings
 
*Today:*

- reviews
- one non-SD meeting

*Blockers or Asks:*

- Kushal: dev_focal rebase to pick up test_rm fix?

# Kev
 
*Yesterday:*
- PR for #632 (logging issue)

*Today:*
- Attempting to replicate test errors
- Review of RC3
- Canada meetings

*Blockers or Asks:*
- ^ Check in on PEO mtgs
 
# Kushal
 
*Today:*
* reviewing https://github.com/freedomofpress/securedrop-client/pull/1164
* Reviewed and merged https://github.com/freedomofpress/securedrop/pull/5610
* Reviewed and merged https://github.com/freedomofpress/securedrop/pull/5614 
* rebased dev_focal at #5544
*Tomorrow:*
 * Hopefully that research thingy
 * reviews + focal work
 * preparing the presentation for "State of the Onion" talk
*Blockers or Asks:*
* none

# Mickael
 
*Yesterday:*
- mac requirements update PR for securedrop client is ready: https://github.com/freedomofpress/securedrop-client/pull/1183
- digital security audit
- dev_focal PR (issues with my qube being OOM, thanks kushal!), will likely merge today

*Today:*
- finish dev_focal review
- help w/ workstation testing/qa as required
- help w/ workstation release
- review seen/unseen work

*Blockers or Asks:*
None

# Ro
 
*Yesterday:*
- Support comms & more in-depth correspondence with a specific instance re: their v3 migration story
- Icinga update
- https://github.com/freedomofpress/securedrop-docs/pull/96 reviewed, merged (thanks Kev!)
- Worked through sd-docs #36 (see below), quick docs PR forthcoming
- PEO questions brainstorming

*Today:*
- IVF and followup
- IR tabletop exercise (thanks Mickael!)
- Support comms
- finish https://github.com/freedomofpress/securedrop-docs/issues/36
- revise https://github.com/freedomofpress/securedrop-docs/pull/71 (thanks Erik!)

*Blockers or Asks:*
- Is Redmine/mailgun alright? Decidedly less spam than usual.