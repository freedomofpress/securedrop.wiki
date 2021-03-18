Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Mickael, Nina, Ro
 
# Topics and Call-outs

## Emergency coverage Thursday/Friday
- Erik will check comms on both days / Kev will lightly monitor

- Thursday: Allie
- Friday: Mickael

## Tor update: https://github.com/freedomofpress/securedrop/issues/5873
- 0.4.5.7 packages are now on the tor mirror for both xenial and focal
- Depending on vulnerability triage:
 - Bump version in securedrop repo (test-only change)
 - Upload debs to apt-test.freedom.press
 - Upload to apt.freedom.press for release once tested

Kev will prepare packages for apt-test

## pip-compile issue

https://github.com/freedomofpress/securedrop-debian-packaging/issues/225

we will eventually need to re-work some of the build logic in https://github.com/freedomofpress/securedrop-debian-packaging/issues/218

## Client export issue 

https://github.com/freedomofpress/securedrop-export/issues/66


# Allie
 
*Yesterday:*
- Client/export release to test
 
*Today:*
- Client/export release to prod
 
*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*
- Prepped apt-test packages for Client & Export releases
 
*Today:*
- Continuing final release for Client & Export
- Addressing comments in reproducible RPM review https://github.com/freedomofpress/securedrop-workstation/pull/666
- Talk prep 
 
*Blockers or Asks:*
- None
 
# Erik
 
*Yesterday:*
- Client/export release support & QA
- Start on NUC10 docs
 
*Today:*
- Finish NUC10 docs, other docs reviews
- Client/export release support
- Help with Focal upgrade messaging as needed
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- NUC10 documentation
- addressing LM docs review
- performance PRs:
  - #5872
  - #5874
- revisiting #5755 (gettext issues)
 
*Today:*

- #5755
- If time allows, Qubes prod env docs
 
*Blockers or Asks:*

- None
 
# Kev
 
*Yesterday:*
- Support
- Poking at upgrade scenario
 
*Today:*
- Building out debian box for libvirt fun -> upgrade boxes
- #5873 - tor updates
 
*Blockers or Asks:*
None
 
# Mickael
 
*Yesterday:*
- audit follow up
- client/export review
- reviewed https://github.com/freedomofpress/securedrop-workstation/pull/666

*Today:*
- more audit follow up, start drafting blog post and issues
- help with client release as needed
- help with tor testing as needed
- reinstall/repair my test instance

*Blockers or Asks:*
None

# Ro
 
*Yesterday:*
- Support  / comms prep

*Today:*
- Docs PR review, small docs changes
- Comms
 
*Blockers or Asks:*
 None
    