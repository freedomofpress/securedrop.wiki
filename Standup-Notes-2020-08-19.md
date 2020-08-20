Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal (async), Mickael
 
# Topics and Call-outs

## SD Client Meeting
- Discussion of read/unread scope & UX, following technical design discussion yesterday.
* Thank you conor for merging the initial focal PR :)

# Allie
 
*Yesterday:*
- PR for running cassettes was merged, a lot of back & forth between me and John (reviewer), which had to do with being able to reproduce cassettes. We're in a much better place now, we can delete/update cassettes easily.
- Read/unread mvp discussion
- Setting up workstation dev vm since my old one stopped opening the terminal app in qubes even though qubes said the vm was running

*Today:*
- Working on PR 1145, which updates current user info during sync. Will require rebasing and will include new cassettes that make the PR look larger than it is. 
- Client mtg fun
- Template consolidation planning

*Blockers or Asks:*
- Issues with qubes dev vm not opening and trying to rebuild it. I'd appreciate help with which is blocking me right now. 

    - Mickael will assist


# Conor
 
*Yesterday:*
- Kernel debugging, see update in https://github.com/freedomofpress/securedrop-workstation/issues/590#issuecomment-676510172
- Reviewed and merged Kushal's initial focal builder PR (https://github.com/freedomofpress/securedrop/pull/5444)
 
*Today:*
- More kernel debugging!
- Responding to thorough review comments by Mickael & Erik on dev RPM PR 
 
*Blockers or Asks:*
- Dev RPM PR: looks like it's mostly docs & comment changes at this point, Mickael anything to call out functionality-wise you'd like to see added still?
 
# Erik
 
*Yesterday:*
- Removed `prod` target from Conor's RPM PR and updated `staging` to also use a locally built RPM
- Updated Weblate screenshot uploader per John's review (now merged)
- Start on sprint prep for Thursday
- HTTPSE onion name policy: will likely be tied to SD directory, Kev to do a bit more research, Erik to create draft

*Today:*
- Read/unread chat & follow-up
- Finish sprint prep
- Actually use Weblate uploader in prod -> associate screenshots with strings
- Catching up w/ Joan on docs work
- Maaaybe SD client sprint task
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- meetings and reviews
 
*Today:*

- review qa playbook (https://github.com/freedomofpress/securedrop/pull/5452)
- focal mod_wsgi, I swear
- maybe https://github.com/freedomofpress/securedrop/pull/5437 if I can get to it

*Blockers or Asks:*

- curious about *FFI upgrade status, for building app code pkg

# Joan
 
*Yesterday:*
 
*Today:*
- Working on docs PR, will address comments

*Blockers or Asks:*
 
# Kev
 
*Yesterday:*
- discussed HTTPSE policy w/ Erik
- updated #5437 and marked it as ready for review
- reviewed #5459 docs PR by Joan and requested some changes

*Today:*
- prep for and do UX interview w/ Nina
- get testinfra PR over the line
- reduce pending SD PR backlog

*Blockers or Asks:*
None.
 
# Kushal
 
*Today:*
 * Reviewed and merged https://github.com/freedomofpress/securedrop-debian-packaging/pull/185
 * Filed  https://github.com/freedomofpress/securedrop-debian-packaging/issues/187
 * Reviewed and merged https://github.com/freedomofpress/securedrop-dev-packages-lfs/pull/57
 * Back into focal packaging land, 

*Tomorrow:*
 * push the focal PR 
 * Fix the issue pointed by Mickael on the cffi update.
 
*Blockers or Asks:*
* None

# Mickael
 
*Yesterday:*
- Reviewed https://github.com/freedomofpress/securedrop/pull/5458
- Reviewed https://github.com/freedomofpress/securedrop-workstation/pull/587
- Template consolidation
*Today:*
- re-review https://github.com/freedomofpress/securedrop/pull/5458
- More template consolidation work

*Blockers or Asks:*
- Just like last sprint, if there are any small dev-related improvements we can do, please nominate for next sprint 

# Ro
 
(On leave until September 14)


