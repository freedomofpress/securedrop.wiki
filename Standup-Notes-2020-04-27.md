Participants (alphabetical): Allie, Conor, Erik, Jen, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

- SecureDrop 1.3.0 Update
   - Merged revised changelog with all PRs including ones missed in initial review
   - Working on test plan, then will cut RC1 with Allie
   - Adding two sections that will be optional, first will be for the Journalist API, second for OSSEC extended testing
   - Kev: Some concern about QA time required, meeting release schedule
   - Tentative agreement to push release to May 12
   - SuperFun test instance will be switched to RC1
   - Potentially available for QA today: Ro, Allie

- SecureDrop Client 0.2.0 Check-In
   - Word wrapping issue
   - Submission key handling PR (Jen will investigate)
   - Erik: Suggesting we fold in some version of https://github.com/freedomofpress/securedrop-client/pull/1071 (wipe clipboard after login)

# Allie
 
*Yesterday:*
 (Friday)
 - Reviewed Kev's changelog draft
 - Prepping for QA by getting hardware ready to test SecureDrop
 - Reviewed John's PR that shows decryption errors in speech bubbles

*Today:*
 - Review Kev's QA Test Plan 
 - Work with Kev as Deputy Release Manager to help cut a release and test if there's time
 - Review Kushal's changes to PR #1050

*Blockers or Asks:*
 - None

# Conor
 
*Yesterday:*
- Pilot install continuation
 
*Today:*
- Non-SD work, ping for review
 
*Blockers or Asks:*
- None
 
# Erik
 
*Yesterday:*
(Friday)
- Grant work
- User interview
 
*Today:*
- Grant work
- Workstation docs/testing as time allows
- Review client security issue
 
*Blockers or Asks:*
None

# Jen
 
*Yesterday:*

- tested securedrop-sdk with latest securedrop-proxy (this is towards making sure we're in a position to release towards the end of this sprint), both looked good in testing so seem ready, so made a PR into securedrop-sdk for that release (next steps are to add to pypi and pip mirror which I'll do in between other things)
- review'd securedrop changelog into release/1.3.0, looks great
 
*Today:*

- Reviewing HTTPSE changes from M when ready
- Jen will look at submission key PR, see if we can get that last widget issue resolved so we can merge
- 1071 look at
 
*Blockers or Asks:*

not particularly high priority but still-

- smallish review here for functional tests, for folks in client land: https://github.com/freedomofpress/securedrop-client/pull/1067
- small review here adding db migrations test to client pr template: https://github.com/freedomofpress/securedrop-client/pull/1073
 
# John
PTO
 
# Kev
 
*Yesterday:*
- Revise changelog / start on QA test plan for 1.3.0
 
*Today:*
- Cont'd on ^^, RC1
 
*Blockers or Asks:*
None

# Kushal
 
*Today:*
 * Worked on #1050 https://github.com/freedomofpress/securedrop-client/pull/1050#issuecomment-620083174
 
*Tomorrow:*
 * pickup #1050 
*Blockers or Asks:*
None
 
# Mickael
 
*Yesterday:*
- HTTPSEverywhere ruleset update
 
*Today:*
- ^^
- PR review, copy & paste docs PR
    
*Blockers or Asks:*
None
 
# Ro
 
*Yesterday:*
 - Support comms, meeting followup
 - Writing: thanks Mickael for reviews
*Today:*
- Meetings
- Incorporate M's changes/get feedback from Harlo
- QA as needed this week    
*Blockers or Asks:*
None        
      