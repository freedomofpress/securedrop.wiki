# Topics and Call-outs

- Translation Tuesday

  - Erin found a reviewer for Simplified Chinese

- Workstation VM naming discussion

Background:

 - Even in a "launch via desktop icon" happy path, users will see names like `sd-svs` in window titles (!), launch/shutdown notifications, device menu, Qubes updater GUI (if we use it), ...;
 - Less happy paths and error messages are likely to arise during beta;
 - Some users are likely to explore the system on their own,;
 - Post-beta, we may _want_ users to interact with Qubes beyond an icon launch path.

 Naming spreadsheet: https://docs.google.com/spreadsheets/d/1G1aE6lJD0D6ksIqJuP-8e3iw_1VEzRiUX_zIj41yA8c/edit#gid=0
 Issue: https://github.com/freedomofpress/securedrop-workstation/issues/285

We won't get to resolution today, but let's check in on spreadsheet and see if we can get closer to consensus by tomorrow.

# Allie

*Yesterday:*
- Reviewed erik's pr getting us closer to the right export language (merged)
- Responded to jen's review for pr that makes our background syncs quieter and adds auto resuming (merged)
- Finished review of libvirt cleanup pr https://github.com/freedomofpress/securedrop/pull/5066

*Today:*
- Test Whonix upgrade PR: https://github.com/freedomofpress/securedrop-workstation/pull/358
- Investigate export bug where repeatedly unlocking a drive fails
- Building debs for proxy
- Investigate reply ordering bug https://github.com/freedomofpress/securedrop-client/issues/653

*Blockers or Asks:*
None

# Conor

*Yesterday:*

*Today:*

*Blockers or Asks:*

# Erik

*Yesterday:*
- Hiring follow-up (assignments, comms, etc.)
- Qubes comms re: partnership renewal
- Client testing
- Review v3 messaging

*Today:*
- More hiring follow-up
- Get Nina up and running on Buster; maybe test print if time allows
- Distribute v3 messaging to select orgs

*Blockers or Asks:*
None

# Jen

*Yesterday:*

- Testing of marek's fix for our udev sadness, I'm gonna let John share the Good News :-)
- Review / discussion of allie's securedrop-client PR fixing multiple issues, now merg'd

*Today:*

- Review/tested/added commits this morning to finish securedrop-log _debian_ packaging, waiting now for Kushal to approve
- working with allie on securedrop-proxy deb package upload for latest release (we have nightlies but not the official release deb)
- next I'm going to start on next step on securedrop-log - adding nightly and then reworking the PR over in securedrop-workstation
- While im waiting for many make all provisions will start on the refactor in securedrop-export

*Blockers or Asks:*

If you have thoughts on https://github.com/freedomofpress/securedrop-export/issues/33 please get loud

# John

*Yesterday:*

- Marek fixed the attachment/removal problems with the devices widget
- much qubes stuff; updated to Buster

*Today:*
- Graphical updater fix: https://github.com/freedomofpress/securedrop/pull/5067
- Proxy exception handling: https://github.com/freedomofpress/securedrop-proxy/issues/13

*Blockers or Asks:*

- None

# Kev

*Yesterday:*
- Reviewed and merged #5066 and #5068 
- Started work on PR to expose source interface address in metadata endpoint (sprint task)
- Release management docs PR

*Today:*
- Follow-up on ^^

*Blockers or Asks:*
None

# Kushal
 
*Today:*
- Tested and updated securedrop-log packaging PR
- Stuck wiih builiding my qubes workstation again, this is while testing https://github.com/freedomofpress/securedrop-workstation/pull/358
 
*Tomorrow:*
 - any reviews 
 - fixing my qubes

*Blockers or Asks:*
- none

# Mickael
 
*Yesterday:*
- Re-reviewed Whonix PR
- Started work on AppArmor - built new kernel, create AppArmor profle & made changes to packaging logic

*Today:*
- Maybe review https://github.com/freedomofpress/securedrop/pull/4988
- Draft AppArmor PR

*Blockers or Asks:*
None

# Nina

*Yesterday:*
- Have figured out how to do help screens, will post version of that soon
- Helping Harris w/ some fundraising tasks
 
*Today:*
- Meeting w/ Erik for Buster upgrade
- Create client ticket for show/hide
    
*Blockers or Asks:*
None