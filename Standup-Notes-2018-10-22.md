Participants (alphabetical): Conor, Emmanuel, Erik, Jen, Kevin, Kushal, Mike, Mickael, Nicholas, Nina

# QA / Release call-outs

- Merge security fix #4 today -- Mickael
- Merge translation changes

# Conor
 
*Yesterday:* Submitted automatic upgrades PR for workstation (https://github.com/freedomofpress/securedrop-workstation/pull/172). Performed kernel upgrade test on 1U servers (https://github.com/freedomofpress/securedrop/issues/3849#issuecomment-431525908).
 
*Today:* Following up on review comments for SDW 172 (above), suggesting a separate PR for closing SDE 148 (https://github.com/freedomofpress/securedrop-workstation/issues/148) as Mickael pointed out is now possible. 
    
*Blockers:* None
 
# Erik
 
*Yesterday:* (Friday) User testing; phone screen and other hiring work
 
*Today:* Release messaging for 0.10.0; more hiring follow-up and UX outreach. OOO early for conference
    
*Blockers:* None

# Heartsucker

Working towards making development & CI for client go smoother. GitHub being funky, so let's chat in Gitter. Would be good to get these merged sooner rather than later so I can work on new things.

# Jen
 
*Yesterday:*

- Merged modal login window
- Thought a bit about how we should handle pushing of changes to servers from clients, write up in a ticket on the client repo, criticism welcome
 
*Today:*
    
- Need to do an SDK release (change needed both for starring PR and the client debian packaging)
- Get all 0.10.0 changes merged in ready for release tomorrow
- rpm strategy meeting after this, feel free to join if you care

*Blockers:*

- None

# Josh

*Yesterday*

- Tried building https://github.com/freedomofpress/securedrop-workstation/pull/170 and failed, will circle 'round with Conor today about that
- Considered SD client application <-> server synch problems (see Jen's update)
- Made a minor change to the client debian package, re-adding PyQt as a dev dependency (https://github.com/freedomofpress/securedrop-client/pull/49)

*Today*

- More client/server sync issues
- Client development

# Kevin

*Yesterday:* QA - upgrade install

*Today:* Mac Mini w/ RC3

*Blockers:* (RC4 for testing)
 
# Kushal
 
*Yesterday:*
- Merged a few small PRs in SDK from the community

*Today:*
 - Reviewed Jen's WIP PR for fixing headers on POST request
 - Reviewed Josh's PR for securedrop-client
 - 
*Blockers:*
None 

# Mike
 
*Yesterday:* Nested virt
 
*Today:* Ensure that logic for spinning up nested virt VMs is working in CI
    
*Blockers:* None
 
# Mickael
 
*Yesterday:* Progress on template meta-packages required for workstation
 
*Today:* As discussed, security fix, RC4 debs. Reviewing Conor's update logic for workstation
    
*Blockers:* None

# Nicholas

*Yesterday:* [Monday] I've been ploughing through GitHub things (not helped by GH being borked this morning). TL;DR LGTM. Have found a few bugs on starring/unstarring, but will push fixes. Would like guidance on test coverage policy too.
 
*Today:* [Tuesday] Working in London. Continue with the next thing assigned to me / finish GH reviews etc... #19 (support for downloading submitted docs)
    
*Blockers:* None

# Nina

*Yesterday:* (Friday) Solid testing session, longer-term research goalsetting; evaluating prototyping tooling for next iteration
 
*Today:* Finish reporting
    
*Blockers:* Need more research participants :)