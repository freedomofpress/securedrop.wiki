Participants (alphabetical): Conor, Erik, Freddy, Harris, Jen, Loic, Mike, Mickael

# Conor

*Yesterday:* Spent time chatting with Mickael about kernel progress.  Would like to switch to hardware testing for kernels. Validating findings we already documented.

*Today:* Take a crack at xenial upgrade path.
    
*Blockers:* None

# Erik

*Yesterday:* Finishing up the scanner integration plan ( https://github.com/freedomofpress/securedrop.org/issues/488 ) and evaluation of threat model/risks w/ Mickael ( https://github.com/freedomofpress/securedrop.org/issues/512 )

*Today:* Mainly non-SD stuff, but will be poking at scanner codebase if time allows
    
*Blockers:* None

# Jen

*Yesterday:* check-for-udpates and update ingration tests

*Today:* Address comments today. Functional tests. Did upgrade test of Alembic branch.
    
*Blockers:* None

# Mike

*Yesterday:* Fresh install testing of xenial

*Today:* ^^
    
*Blockers:* None

# Mickael

*Yesterday:* New grsec patch solved the problem we had. Issue backporting some upstream patches. Tested everything in prod VMs. Have those kernels in apt-test with SecureDrop packages and new Tor version.

*Today:* Testing on hardware today, being mindful of rollback kernel in
    
*Blockers:*

## Extended discusse

- Conor to take a look at #3479 