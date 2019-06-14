Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina (async)

# Topics and Call-outs

- Python 3 mod_wsgi! (Unsatisfied pip dependency on clean install. We're pulling in unneeded system Python dependencies.)

- Next steps for client logout impl on this sprint. Current PR: When user clicks on logout, it will immediately hit logout endpoint. Attempts to log out in the background.
   - Mickael will update existing PR #418 to log user out immediately, then send token revocation request (and report failure if warranted)
   - Jen will file follow-up issue for investigating  "priority queue" or similar approaches that could be used to urgently keep retrying jobs like logout, deletion indefinitely
   - No work on token revocation retry behavior this sprint

# Allie

*Yesterday:*
- Reviewed deauth queue PR
- Tech discussions re: replies, file downloads -> good topic for client meeting
- User research planning: will start taking notes re: Qubes usage

*Today:*
- Review https://github.com/freedomofpress/securedrop-client/pull/421
- Review SDK PR
- Work on getting DownloadJob PR back in a reviewable state

*Blockers or Asks:*
None

# Conor

*Yesterday:*
- Started review of linkchecker PR, Kev handled it
- Otherwise, non-SD backend work (no nightly packaging progress to report)

*Today:*
- Review of py3 mod_wsgi PR by John

*Blockers or Asks:*
- None

# Erik

*Yesterday:*
- Sprint planning and associated follow-up
- Survey iteration & research planning
- SD support call

*Today:*
- Survey launch prep & client outreach prep

*Blockers or Asks:*
- None

# Jen

*Yesterday:*

- did the N reply attempt PR in client: https://github.com/freedomofpress/securedrop-client/pull/421

*Today:*

- https://github.com/freedomofpress/securedrop-debian-packaging/issues/48 make these CI changes and tiny release docs change

*Blockers or Asks:*

- None

# John

*Yesterday:*

- py 3 dev env changes: https://github.com/freedomofpress/securedrop/issues/4519

*Today:*

- investigating mod_wsgi dependency problems

*Blockers or Asks:*

- None

# Kev

*Yesterday:*
- Reviewed link checker PR to get it to pass CI, has since been merged
- Worked on 4266 (admin workstation reprovisioning), hope to PR in place soon -- docs only, but could lead to follow-up tasks for automation

*Today:*

- More on ^ 
- Kernel testing

*Blockers or Asks:*
None

# Kushal
 
*Today:*
 - Reviewing of the mod_wsgi python3 PR
 - New PR for first name last name https://github.com/freedomofpress/securedrop-sdk/pull/92
 - Started working on https://github.com/freedomofpress/securedrop-sdk/issues/86
*Tomorrow:*
 - finishing off a pr for 86 (ETag support in SDK)
 - any required review
*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
- Opened client PR 418 for logging out

*Today:*
- Working on kernel testing, kernel workstation builds
    
*Blockers or Asks:*
None

# Nina (async)

*Yesterday:*
- Workstation Export stuff
- Zeplin clean-up
- Beta files-pane design stuff
- Research strategy review meeting w/ Erik/Allie
 
*Today:*
- Survey updates (screenshots + text edits)
- Post Export stuff for circulation
- Finish first pass at help pane spec
    
*Blockers or Asks:*
 