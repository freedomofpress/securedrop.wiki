Participants (alphabetical): Conor, Emmanuel, Erik, Heartsucker, Jen, Kevin, Kushal, Mike, Mickael, Nina

# Call-outs

- Code review time slot tomorrow; nominate to remove unless needed for critical path work
- Testing requirements for app-test. Role is still running in staging. -> More discussion in Gitter
- Jen: I made a PR which runs the application/functional tests for each PR against Xenial. Will fail for now, so we would merge changes with failing CI for that one test. Needs repo-wide settings change. (Consensus to proceed.)

# Conor

*Yesterday:*

Started work on apt-test channel for Xenial vs. Trusty

*Today:*

^^

*Blockers:*

# Emmanuel
 
*Yesterday:* Light work on Xenial messaging, non-SD work
 
*Today:* Wrapping up Xenial messaging is highest priority, other support tasks, non-SD work
    
*Blockers:* None

# Erik

*Yesterday:* 

- More work on Xenial/Workstation scoping & timeline, discussion w/ Jen. Aiming for June for the pilot seems much more plausible than April, so will seek to finalize that w/ Trevor
- Some milestone cleanup related to the above
- Non-SD work

*Today:*

- More follow-up from Xenial/Workstation scoping & timeline. Mickael, may ping about some beta scoping questions
- Draft blog post for workstation audit (deferred from yesterday)
- Final edits on Xenial advisory. Plan of record is to post by EOD tomorrow, no docs.securedrop.org changes at this point.
    
*Blockers:*

- None

# Heartsucker

Working on client stuff. Opened #227, how we may want to restructure API calls. https://github.com/freedomofpress/securedrop-client/issues/227

# Jen

*Yesterday:*

- Mostly fixed CI

*Today:*

- File Xenial test failure tickets & start fixing

*Blockers:*

None

# Kev

*Yesterday:*

- Investigate upgrade path for older workstaitons

*Today:*

- Support calls
- Progress on upgrade issue, work on docs
- If time available, more work on JI alerts for Xenial upgrade

*Blockers:*

None

# Kushal
 
*Yesterday:*

- Made a list of difference of packages between libvirt-staging-xenial and trusty upgraded to xenial https://github.com/freedomofpress/securedrop/issues/3965#issuecomment-454782755
- Working on finding details about missing packages found on the same.
- Running tests on xenial staging and figuring out the failures (the tests are still running). 
 
*Today:*
 - Will start digging on each of the test failure
 
*Blockers:*
- None

# Mickael
 
*Yesterday:*

- Updated 4023 (Apache config for DELETE method and ETags), ready for re-reviews

*Today:*

- Reviewing Conor's grsec build logic PR
- Picked up 3966 (run infra tests based on Xenial), some issues with nested-virt
    
*Blockers:*

Blocked on 3966, may need Conor/Mike help

# Mike
 
*Yesterday:*

- Was able to bump weblate to a version that seemed to fix a lot of contributor-reported issues. Can't bump to latest stable. Talking to core contributors to suss it out -- will likely timebox.
 
*Today:*

- More on ^^, backups, alerting, logs. 
    
*Blockers:*

None
