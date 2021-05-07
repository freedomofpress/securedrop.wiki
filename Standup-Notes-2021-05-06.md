Participants (alphabetical): Allie, Conor, Erik, John, Kevin,  Ro

# Top priorities

1) Complete first iteration of Safe Deletion for SecureDrop Client 

2) Complete deliverables for SecureDrop 1.8.2, test them, and issue a point release

3) Update TemplateVMs to Fedora 33

# Topics and Call-outs

## 1.8.2
- Ansible update - no need to merge into point release, aiming to release w/ 2.0.0

## Pip updates
- https://github.com/freedomofpress/securedrop-debian-packaging/issues/225 still an issue? 
- Allie encountered again yesterday on proxy PR ,but resolved. Work still needed on 225, or?

# Allie
 
*Yesterday:*
- sprint planning
- merged mickael's pillow update
- responded to review: https://github.com/freedomofpress/securedrop-client/pull/1256
- updated pip dependencies for proxy to fix safety issue: https://github.com/freedomofpress/securedrop-proxy/pull/88

*Today:*
- review erik's network error PR
- pick back up drop shadows
- small off-sprint cleanup PR for proxy pip requirements

*Blockers or Asks:*
- None

# Conor
 
*Yesterday:*
- Started process for key rotation https://github.com/freedomofpress/securedrop/issues/5923
 
*Today:*
- Will submit PR for new `securedrop-keyring` addition, tagging Kev for review
- Stretch goal: chip away at review, will start with two (2) SDW PRs
 
*Blockers or Asks:*
- Kev, stand by for review ping
 
# Erik
 
*Yesterday:*
- v2 removal for SDW ready for review; also fixes a dom0 test failure: https://github.com/freedomofpress/securedrop-workstation/pull/694
- Reviewed Xenial removal docs udpates

*Today:*
- More hiring prep
- Infra retro re: recent Xenial updates
- Work on fedora-33 migration for SDW

*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- adding postinst configuration of Postfix on mon
 
*Today:*

- struggling with libvirt staging? wth?
- updating i18n/i18n to get demo site working after Xenial EOL
- point release stuff
 
*Blockers or Asks:*

- has anyone gotten a clean staging run on Debian lately?

    - Conor will follow up as needed

 
# Kev
 
*Yesterday:*
- Prep work on 1.8.2, will push up release branch as soon as all milestone PRs are merged
 
*Today:*
- Looking at OSSEC PR
- Release key update prep
- Support  tasks

*Blockers or Asks:*
None
 
# Ro
 
*Yesterday:*
 
*Today:*
- Support, hiring
- Directory updates - onion names, v2 delisting
 
*Blockers or Asks:*
None
 
    