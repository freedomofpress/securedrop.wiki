Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kushal (async), Mike, Mickael, Nina (async)

# Topics and Call-outs

Release updates:
- Apparmor fix merged into develop and release branch
- John and Kushal worked on translations. Testing logic changes meant i18n tests failed. John pushed a fix for that this AM. Now it looks like tests are running and both PRs are open, running CI. Once those are merged, we can cut RC2 to test fix for AppArmor issue. Kev/Mickael will merge i18n PRs when ready.
- Jen: Do we want to cut RC2 given delays?
- Mickael: OK, let's cut release tag and do pre-flight testing

# Allie

*Yesterday:*
- Reviewed Queue PR, which was merged
- Removed sessionmaker passing from the client: Closed https://github.com/freedomofpress/securedrop-client/issues/382
- Fixed sync bug by adding back the code to send a signal to the GUI when a refresh is complete: Merged https://github.com/freedomofpress/securedrop-client/pull/387

*Today:*
- Troubleshoot and work on issue #361 - file decryption UI bug
- Create slides for tomorrow's client presentation
- Given time, write tests for https://github.com/freedomofpress/securedrop-client/issues/388

*Blockers or Asks:*
-None

# Conor

*Yesterday:*
- Visual review (funcitonal review still to come) of SDW export flow https://github.com/freedomofpress/securedrop-workstation/pull/259
- Submitted PR for SDW template RPM usage: https://github.com/freedomofpress/securedrop-workstation/pull/260

*Today:*
- Focused on release backend

*Blockers or Asks:*
- None

# Erik

*Yesterday:* 
- Release messaging (ready for review: https://docs.google.com/document/d/1C9KaHslvGxk_3bjV0jgqj-MUQ6t6EVpJEWUaTNPGzZk/edit# )
- SecureDrop Workstation funding proposal (budget work)
- [Start] Prep sprint planning materials
- [Start] UX sprint review and prioritization
- Filed https://github.com/freedomofpress/securedrop-client/issues/391 as a result of discussions
- Hiring work re: Newsroom Services Coordinator (CV review)

*Today:*
- [Finish] UX sprint review and prioritization
- [Finish] Prep sprint planning materials
- Distribute release comms for 0.13.0
- Hiring work re: Newsroom Services Coordinator (Phone Screen, Interview Prep)

*Blockers or Asks:*
- Need sign-off on release messaging

# Jen

*Yesterday:*

- Lots of meetings
- Reviewed some client PRs and made followup issues as a result of discussion

*Today:*

- Release
- If things go extremely smoothly (heh heh) then I'll return to client land to continue figuring out the remaining test issues on Allie's refactor-session branch

*Blockers or Asks:*

For anyone not working on release stuff:
- PRs ready to merge: https://github.com/freedomofpress/securedrop/pull/4459
- All three PRs here are also marked ready to go: https://github.com/freedomofpress/securedrop-debian-packaging/pull/43#issuecomment-496738544

# John

*Yesterday:*

- export testing
- started on docs PRs
- translation merge
- fixing i18n_tool.py (PR pending) for broken translator names

*Today:*

- fixing translation tests
- finishing i18n_tool.py
- finishing docs PRs

*Blockers or Asks:*

- None

# Kev
Out for a bit

# Kushal
- Misunderstood the translation PR to be working.
- Worked on https://github.com/freedomofpress/securedrop-workstation/tree/svs_disp_libre for #205, I think it is ready for PR but the tests were not running for kushal
 
*Tormorrow*
- Create the PR after finishing off anything remaining for #205 of workstation
- Note: there will be a all day powercut for kushal tomorrow, means I will work on slow mobile network in the cafes.

# Mickael
 
*Yesterday:*
- QA, release activities
- Testing workstation template PR
- Addressed comments on export

*Today:*
- Review and release activities
    
*Blockers or Asks:*
None

# Mike
 
*Yesterday:* (out yesterday). Met with CircleCI rep Monday regarding new compute based plans
 
*Today:* k8s PRs closing. Infrastructure research tickets
    
*Blockers or Asks:* Are ya'll interested in CircleCI trial and talk with reps?
 
# Nina
Yesterday: 
    -Head exploded
    - Lots of Reply/Network fail stuff
    - Good 1:1 time w/ Allie
    - Rando scoping/planning
Today:
    - Head re-assembly
    - Finishing tickets for this Sprint
    - (Empty pane stuff, Flag For Reply, anything else)