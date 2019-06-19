Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael

# Topics and Call-outs

Release updates:
- Signing ceremony for 0.13.1 release tag is done and ready to push
- Mickael has signed off on release comms; docs PR backport pending (Erik will do after standup)
- There was a minor issue w/ bandit (behavior change in specifying paths), fixed and backported to release branch
- Small CI fix that is only in the release branch
- Ready for pre-flight testing once tag is pushed

# Allie

*Yesterday:*
- Paired with Jen on testing and pushing securedrop-client 0.0.8 tag
- Reviewed PR #421 api retries

*Today:*
- Address review comments on download job PR #427
- Create deb package for securedrop-client in debian-packaging repo and submit a PR for Kushal to review
- Similar changes for securedrop-proxy

*Blockers or Asks:*
- None

# Conor

*Yesterday:*

- Created GH bot account for SD nightly package builds

*Today:*
- SD point release machinery

*Blockers or Asks:*
- None

# Erik

*Yesterday:*

- Release comms for 0.13.1
- First round of survey revisions

*Today:*

- More survey revisions & testing
- Distribute release comms
- Hiring (panel interview for Newsroom Services Coordinator)

*Blockers or Asks:*
- None

# Jen

*Yesterday:*

- securedrop-client 0.0.8 release/tag with Allie
- made securedrop-client update_version.sh script and CI job for deb packaging builds, got approved thanks kushal

*Today:*

- push 0.13.1 tag after this meeting so deb build can commence, other normal release tasks
- will do securedrop-proxy update_version.sh script and update CI job for deb packaging (i.e. reopen https://github.com/freedomofpress/securedrop-proxy/pull/36)
- will look at whatever is going on with the weird exception behavior discovered in securedrop-client retry PR (to figure out if its my diff or the SDK)

*Blockers or Asks:*

none

# John

*Yesterday:*

- PTO

*Today:*

- https://github.com/freedomofpress/securedrop/issues/4519 (Python 3 dev env changes)

*Blockers or Asks:*

- Not really; Kushal and I need to sort out https://github.com/freedomofpress/securedrop/issues/4415 tomorrow

# Kev

*Yesterday:*
- Fresh install on NUC5 for 0.13.1
- Reviewed docs PR
- Updates to #4266

*Today:*
- Release related tasks
- Work on functional test coverage 

*Blockers or Asks:*

# Kushal
 
*Today:*

- Failed to build prod vms (due to timeout)
- Merged https://github.com/freedomofpress/securedrop-sdk/pull/92
- Reviewed https://github.com/freedomofpress/securedrop-client/pull/422
- Built packages for securedrop-proxy and client locally (will push after the standup, want to pair up with Allie).
 
*Tomorrow:*
 - Review and travel to Bangalore
*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
- Worked on pushing changelog for 0.13.1 release
 
*Today:*
- Standing by for pre-flight testing
- Pushed WIP PR in securedrop-client repo to deal with bandit bug -- some files are being skipped because bandit can't parse the file (see client issue #429)
- Built a new kernel this AM (vuln in Linux networking stack) for 0.14.0
    
*Blockers or Asks:*
None