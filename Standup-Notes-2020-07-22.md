Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Mickael, Ro
 
# Topics and Call-outs

## SecureDrop 1.5.0 Release

- Release ticket: https://github.com/freedomofpress/securedrop/issues/5368
- QA matrix: https://docs.google.com/spreadsheets/d/1Y8Kiy0NzWxKsoKy9KmmtfQNpCWZxZsbDymP6yJg7FJs/edit#gid=373736950
- Have one more docs PR to backport; let's say EOD cutoff for anything else to go into RC3?

    - No RC needed unless code changes land that need to be backported

- Mickael to do Mac Mini testing (hybrid testing), more RC2 testing on NUCs to come
- For docs, we'll create a branch called `stable` that will have the release tag pushed to it -> redirects will need to be updated again

## Other

- SecureDrop Client Backlog Review After Standup
- Any quick automation wins (release-related or otherwise)

# Allie
 
*Yesterday:*
- Closed issue 1078 in securedrop-client repo to add doc tests and cleanup stylesheets; started a wiki page with docs: https://github.com/freedomofpress/securedrop-client/wiki/Project-Patterns
- Started a new PR to support building projects that have a requirements/ directory: https://github.com/freedomofpress/securedrop-debian-packaging/pull/183 (will resolve build failure) - pairs with https://github.com/freedomofpress/securedrop-client/pull/1128 
- Addressed review comments for debian-packaging docs https://github.com/freedomofpress/securedrop-debian-packaging/pull/180

*Today:*
- Poke at client resize issue, other sprint tasks if time allows

*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*
- Resolved apt-test package deletion behavior, with improvements suggested by Maeve
- Workstation config PR: always use RPM logic, even in dev env https://github.com/freedomofpress/securedrop-workstation/pull/587
 
*Today:*
- More master -> main branch conversion. Mickael, the three latest repos have had the config you wrote applied, please review in GH and toss back
-  Fundraising event prep

*Blockers or Asks:*
- See above
 
# Erik
 
*Yesterday:*
- Work with Ro on pre-release comms
- Bit of sprint prep
- PR for adding deprecation warning to securedrop-admin (Workstation): 
  https://github.com/freedomofpress/securedrop-workstation/pull/593

*Today:*
- More sprint prep, backlog review
- Poke at open PRs, remaining sprint tasks as time allows (maybe securedrop-admin rename)
 
*Blockers or Asks:*
None

# John
 
*Yesterday:*

- release stuff
- reviewed #5391
 
*Today:*

- QA
- UI flicker issue
- Maybe starting on template consolidation, but unlikely

*Blockers or Asks:*

- Just a last call for anything that needs to go into 1.5.0
 
# Kev
 
*Yesterday:*
- Reviewed https://github.com/freedomofpress/securedrop-debian-packaging/pull/180
- completed 1U QA for RC2
- merged https://github.com/freedomofpress/securedrop/pull/5395, reviewed https://github.com/freedomofpress/securedrop/pull/5396 (docs backports)

*Today:*
- client backlog
- RC2 NUC5 QA
- LM tasks as required

*Blockers or Asks:*
None
 
# Kushal

PTO 

# Mickael
 
*Yesterday:*

- Slightly broke my dev env, 
- first pass on https://github.com/freedomofpress/securedrop-workstation/pull/587/files

*Today:*
- RC2 QA (mac mini)
- default branch changes
- maybe review deprecation warning for SDW

*Blockers or Asks:*
None

# Ro
 
*Yesterday:*
- meetings 
- pre-release comms
- QA docs
 
*Today:*
- rc2 QA
- pair with Conor re fundraiser (pm)

*Blockers or Asks:*
- none