Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

## 1.8.0 update
- Migration process for QA is documented in https://github.com/freedomofpress/securedrop/issues/5794#issuecomment-789308979
- RC2 should be good to go once 5834 lands and is backported; testinfra can go in later
- John will help with migration path testing
- Kev/Ro will chat about migration docs
- Deferring removal of SSH config for now - https://github.com/freedomofpress/securedrop/issues/5833 - does not in fact make things much easier, too much complexity at this late stage
- Low priority, Conor or John will poke at removal of upload-screenshots tool

## Dependency review process
- We'll pick up use of diff review mailing list again; Kushal will send recent review to the list

## TLS certificates for onion services at 30Euro per year
- https://kushaldas.in/posts/get-a-tls-certificate-for-your-onion-service.html
- Interesting reading by Tor Project: https://community.torproject.org/onion-services/advanced/https/
- Let's follow LetsEncrypt support for Onion DV, e.g. https://github.com/letsencrypt/boulder/issues/4620

# Allie
 
*Yesterday:*
- Issue 41; ready for re-review
 
*Today:*
- Will update test plan, more on ^
 
*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*
- Continued 1.8.0-rc1 QA, so far so good
- Server maintenance: rebuild rpm & deb servers, shut down pypi mirror.
 
*Today:*
- Standing by to assist with Workstation releases
- Otherwise review elsewhere
 
*Blockers or Asks:*
- None

# Deeplow
 
*Yesterday:*
- Investigated per-source dispVM and presented a solution https://github.com/freedomofpress/securedrop-workstation/issues/333
 
*Today:*

*Blockers or Asks:*
 
# Erik
 
*Yesterday:*
- 1.8.0 pre-release comms
- SecureDrop Client QA
 
*Today:*
- SecureDrop Workstation QA as needed; flesh out config package release plan
- More UXFund fun
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- Looked into environment markers for maintaining separate requirements files
 
*Today:*

- reviewing #5825
- looking into #5840 (systemd-timesyncd service error on Focal install)
- more review/QA as needed (xenial -> focal on nuc7)
 
*Blockers or Asks:*

- None
 
# Kev
 
*Yesterday:*
-  Fixup work on 5834
- Worked through Focal migration on NUC8

*Today:*
- Poked at testinfra failures
- Test plan against migrated focal instance
- Chat w/ Ro about migration docs
 
*Blockers or Asks:*
Chat w/ Ro, John as needed

# Kushal
 
*Today:*
 * https://github.com/freedomofpress/securedrop-client/pull/1222 reviewed and merged
   - noticed too many flaky test, updated the info in the relevant ticket
   - https://github.com/freedomofpress/securedrop-client/issues/1139
 * https://github.com/freedomofpress/securedrop-debian-packaging/issues/218
*Tomorrow:*
 * as required
*Blockers or Asks:*
 * None

# Mickael
 
*Yesterday:*
- Reviewed conor's fix
- PyYAML PRs:
    - https://github.com/freedomofpress/securedrop-sdk/pull/155

    - https://github.com/freedomofpress/securedrop-debian-packaging/pull/220

    - https://github.com/freedomofpress/securedrop-proxy/pull/82


*Today:*
- Review issue 41
- help with rc2/release tasks
*Blockers or Asks:*
 packaging docs updates 

# Nina
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Ro (async)
 
*Yesterday:*
 - Pre-release messaging
 - Small amount of QA

*Today:*
- QA, focus around backup/restore; currently stepping through https://github.com/freedomofpress/securedrop/pull/5834 on hardware
- SD workstation-related meeting

*Blockers or Asks:*
- none
    