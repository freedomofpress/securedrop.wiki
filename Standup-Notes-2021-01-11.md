Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal (async), Mickael, Ro
 
# Topics and Call-outs

## Tor v3 stability

- Tor reported v3 stability issues over the weekend due to v3 implementation problem

    - https://twitter.com/torproject/status/1348416870249074688

    - https://gitlab.torproject.org/tpo/core/tor/-/issues/40237


No fix yet. May be client-only issue that'll be fixed in browser. Potential action: Release package update independently if it doesn't align with release timeline

## 1.7.0

Release issue: https://github.com/freedomofpress/securedrop/issues/5689

- Feature-freeze EOD tomorrow
- New v2/v3 messaging was merged last week: https://github.com/freedomofpress/securedrop/pull/5679
- OSSEC PR pending: https://github.com/freedomofpress/securedrop/pull/5682
- Allie/Kev to collaborate on changelog & test plan
 
# Allie
 
*Yesterday:*
(Friday)
- Worked on scaling the source list preview with the client window and opened a PR (still working on unit tests)
- Continue to debug issue i'm calling the "fitted text" issue with other draft pr; will share example program to assist with debugging

*Today:*
- Changelog
- cont'd work on ^^

*Blockers or Asks:*
- None

# Conor
 
*Yesterday:*
- Kernel build process for 5.4 SD. Using simpler process in https://github.com/conorsch/kernel-builder (rather than https://github.com/freedomofpress/ansible-role-grsecurity-build/, which doesn't support newer grsec patches yet)
- Review of ongoing reproducible wheels for SDW packaging
- Re-approve SSH client PR https://github.com/freedomofpress/securedrop/pull/4366
 
*Today:*
- The same: build a 5.4 kernel for first attempt with Focal
- Looks like new wheels are required in packaging PR, according to Kushal https://github.com/freedomofpress/securedrop-debian-packaging/pull/213
 
*Blockers or Asks:*
- Kev and/or Mickael: I'm using simpler kernel build process in https://github.com/conorsch/kernel-builder, if you have strong feelings let's discuss!
- Allie: Please chime in on https://github.com/freedomofpress/securedrop-client/pull/1203 if you can explain those multiple wheel hashes, otherwise I'll work it out with Kushal so it's documented
 
# Erik
 
*Yesterday:*

(Friday)
- Docs review, screenshots PR: https://github.com/freedomofpress/securedrop-docs/pull/129
- Poke at sd-devices issue on sprint

*Today:*
- Further follow-up on sd-devices issue ^^
- Review community docs contribution
- Small bits of JustWorks/Canada PEO related follow-up

*Blockers or Asks:*
None
 
# John
 
*Yesterday:*
 
*Today:*

- finishing Chinese PR
- qubes testinfra
- client path fix
 
*Blockers or Asks:*

- no; Kushal corroborated and approved the Ansible fix :^)
 
# Kev
 
*Yesterday:*
(Friday)
- Docs for admin UI
 
*Today:*
- Finish up admin docs
- Test plan for 1.7.0
- Safe Deleton if time allows
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*

* 
* Reviewed https://github.com/freedomofpress/securedrop/pull/5666 - sshd config (not tested on vm yet)
* Reviewed ssh on reboot PR https://github.com/freedomofpress/securedrop/pull/4366 (fixes the problem on my setup)
* Reviewed and merged https://github.com/freedomofpress/securedrop/pull/5683 (faster unit tests)
 
*Tomorrow:*
 
*Blockers or Asks:*
 
# Mickael

*Yesterday:*
- Reviewed https://github.com/freedomofpress/securedrop-client/pull/1211
- Opened a couple of PRs for safety updates/pip dependencies
   - https://github.com/freedomofpress/securedrop-client/pull/1208
   - https://github.com/freedomofpress/securedrop-sdk/pull/153

*Today:*
- More  review as needed
- Prep for SecureDrop talk on Wednesday

*Blockers or Asks:*
None

# Nina

taking a break
 
# Ro

*Today:*
- See internal comms for Support update
- morning was support comms
- working on docs tasks + sprint tasks from last week. Skipping afternoon meetings hoping to make a lot more headway.
- a batch more (~3-4 more) friendly onion names, probably for tomorrow

*Blockers or Asks:*
- ask: Erik, can we coordinate tweet/toot/publication of new instance in directory