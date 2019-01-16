# Call-outs

- No support sync planned for today, will share Xenial messaging internally when ready
- Value of potential travel for closer coordination on Xenial work pre-0.12.0
 
# Conor

*Yesterday:* Reviewed Xenial AppArmor PR, requested minor changes. 

*Today:* Starting work on "xenial" apt channel for apt-test. Don't expect to finish, but can lay out skeleton. Mostly backend work. Heads up, early stop time for me today.

*Blockers:* None

# Emmanuel
 
*Yesterday:* Xenial docs, non-SD work
 
*Today:* Wrapping up initial Xenial docs (on my end) and non-SD work
    
*Blockers:* None

# Erik

*Yesterday:* 

- Hiring
- A bit of help on "Xenial is comming" messaging
- Workstation/Xenial planning
- Non-SD/operations work
 
*Today:*

- Non-SD/operations work
- Near-final review of "Xenial is coming" messaging
- Workstation/Xenial planning
    
*Blockers:*

None

# Jen

*Yesterday:*

- While looking into this PGP journalist reply issue, also found that a bunch of other tests were failing when using Xenial :-o
- Since we need to fix these tests without breaking Trusty for the overlap period, modified the dev env logic to have two Dockerfiles one Trusty one Xenial and one can run in either environment, so there's a make test-xenial target to run the app code tests using Xenial to surface these issues. 
- Started adding the execution of these tests in a separate CI job for rapidly iterating
- Noticed security checks disabled in CI, so fixed that in a separate PR while I'm at it

*Today:*

- May file follow-up issues from Xenial testing
- Where I left off last night I was at the stage of figuring why the docker layer caching logic is not working with my new CI job, will figure it out today
- Doing a run through securedrop-client to unblock others for tomorrow

*Blockers:* May ping for help with CI if needed

# Kev

*Yesterday:*

*Today:*

- For workstation updates, looking at Ansible role for 0.3->0.4 -- may not need to do as much as we initially thought. Verifying, writing docs

*Blockers:*

- None

# Kushal
 
*Yesterday:*

- Released securedrop-sdk 0.0.5
- Reviewed #4034 https://github.com/freedomofpress/securedrop/pull/4034#pullrequestreview-192547764
- Rest of the went into the rabbit hole called Vagrant, check the gitter for details of many errors. We should really have something better than this.
 
*Today:*
 
*Blockers:*

- What should be do next https://github.com/freedomofpress/securedrop/issues/3965 ? Comparison with fresh install; main focus for tomorrow

# Mickael
 
*Yesterday:*
- Merged #4034
- Amended #4023 and opened #4032 -> https://github.com/freedomofpress/securedrop/issues/4032
- Non-SD stuff
 
*Today:*
- Looking at #4015 review comments (currently locally testing fix)
    
*Blockers:*
- None

# Mike
 
*Yesterday:* Weblate investigation and re-scoping of work
 
*Today:* Working on getting weblate to latest version on staging server. Upgrading SD forum.
    
*Blockers:*
- None
 
# Nina

- Focused on VisDe, will be sending Jen/Erik some materials for review, preparing for tomorrow's monthly meeting