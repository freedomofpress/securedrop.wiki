Participants (alphabetical): Allie, Conor, Erik, Heartsucker (async), Jen, John, Kevin, Kushal (async), Mike (async), Mickael, Nina

# Topics and Call-outs

- Release update

- Testing going OK, have concluded fresh install tests for Mac Minis and NUC7s
- Starting upgrade tests for Mac Minis

(Erik) Pre-release messaging draft: https://docs.google.com/document/d/1oDqDRs7hOV-fnRWMXVxxQdt8IBUvvX_PCbAunU8a7Is/edit#

Large file upload issue - probably not a regression, will continue testing at lower priority

# Allie

*Yesterday:*

- Review of PR 374 for securedrop-client, impl of API queue

*Today:*

- Cont'd review of queue work, work on failing tests + add commits as warranted

*Blockers or Asks:*

- None

# Conor

*Yesterday:*
- Heavy backend focus, non-SD review

*Today:*
- Brief review-and-merges:
    - https://github.com/freedomofpress/securedrop-workstation/pull/174
    - https://github.com/freedomofpress/qubes-template-securedrop-workstation/pull/8
- Otherwise, heavy backend focus

*Blockers or Asks:*
- None

# Erik

*Yesterday:* 

- Support & hiring work
- OTF proposal work
- Pre-release messaging

*Today:*

- Support & hiring work
- Work on two funding proposals
- Distribute pre-release messaging

*Blockers or Asks:*

None, will be heads down in docs for much of the day though

# Heartsucker

First queue iteration done, tests remaining

# Jen

*Yesterday:* Got https://github.com/freedomofpress/securedrop/pull/4425 ready for re-review (given the scope of the changes it would be good to have another person look at my changes prior to merge, I will note on the PR that I approve Allie's commits)

*Today:*

- Might take over and merge https://github.com/freedomofpress/securedrop-client/pull/358 (just type hints)
- Help with anything over in the client repo, e.g. I can help with review of the queue
- Kushal and I chatted about making a wee test suite for the various scripts in the debian packaging repo for in particular the security test cases (i.e. ensure that build fails in all the scenarios that we expect) to make modifying the requirements files easier/safer, might do that (in a separate PR)

*Blockers or Asks:*

None

# John

*Yesterday:*

- NUC7 fresh install QA

*Today:*

- NUC7 upgrade QA
- Potentially review first/last name PR: https://github.com/freedomofpress/securedrop/pull/4425 , docs updates

*Blockers or Asks:*

- None

# Kev

*Yesterday:*
- Mac Mini fresh install QA
- Large upload issue investigatoin

*Today:*
- Mac Mini upgrade QA
- Debugging a Tails issue w/ mounting persistent volumes due to potential Tails version incompatibilities (3.8 stick can't be mounted in newer version). Seems like Nautilus-only issue

*Blockers or Asks:*
None

# Kushal
 
*Today:*
 - Reviewed and merged https://github.com/freedomofpress/securedrop-client/pull/377
 - Reviewed and approved https://github.com/freedomofpress/securedrop-workstation/pull/174
 - Digging into my Qubes setup for non-working client
 
*Tomorrow:*

*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
- Non-SD work
- Poking at export prototyping
 
*Today:*
- ^^
- QA for NUC5s
    
*Blockers or Asks:*
None

# Mike (async)
 
*Yesterday:* Infrastructure pipeline work, Fighting cloud IAM rules
 
*Today:* Pulling PRs from yesterday's work, creating custom IAM rules
    
*Blockers or Asks:* None
 
# Nina

*Yesterday:*
 
*Today:*
- OTF funding, Internews reporting
- Iteration on reply failure / network activity indicator
- Looking forward to David's presentation at tomorrow's UX meeting, will present updates on above 
    
*Blockers or Asks:*
None