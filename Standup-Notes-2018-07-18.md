Participants (alphabetical): Conor, Emmanuel, Erik, Jen, Kevin, Kushal, Mike, Mickael
 
# Conor
 
*Yesterday:* Looked at reproducing Mickael's work on Qubes template generation. Spent time with molecule-xenial migration: blocker detected.
 
*Today:* 
    
*Blockers:* Will put steps to reproduce in molecule xenial PR
  
# Erik
 
*Yesterday:* Non-SD and support work; added delete/download flows to interactive prototype at https://eloquence.github.io/workstation-messaging/#benignartichoke1_page
 
*Today:* Mostly non-SD work, add file menu to prototype ^^
    
*Blockers:* None

# Jen
 
*Yesterday:* HOPE! Remainder of comments on API. Tried to reproduce Tails bug about updater not accepting sudo password, but could not.
 
*Today:* Help out on functional testing branch if needed; will continue to address comments.
    
*Blockers:* None

# Kevin

*Yesterday:* 

*Today:* Looking at submission issue and replicating in staging env. 

*Blockers:* None
 
# Kushal
 
*Yesterday:* Tried to reproduce Tails updater bug. Added comments to API PR.  Could use help on functional test PR, some random test cases failing
 
*Today:*
 
*Blockers:*
 
# Mike
 
*Yesterday:* Kubernetes/infra work. 
 
*Today:* Shifting gears to molecule-xenial. 
    
*Blockers:* None
 
# Mickael
 
*Yesterday:* Experienced same issue Conor is getting; using molecule scenario getting SSH error. Curious to see what the problem is. Will be working on Qubes template.
 
*Today:* Reviewing journalist API
    
*Blockers:* None

## Extended discussion

Conor: Still getting one failing test in the functional tests. Jen - can you reproduce? If you do rebase, ping, and happy to test again.
- force installation of torsocks in container
- run_xvfb commented out

Jen will rebase base branch
Conor will pull latest and greatest from functional test