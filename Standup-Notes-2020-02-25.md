Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

Reminder: SecureDrop Workstation Pilot check-in later today

Client stuff:
- Quick check-in re: sources without keypairs scenario in client
- "Last refresh" 
 
# Allie
 
*Yesterday:*
- Addressed feedback from Jen's review & we merged #666! 
- Investigated securedrop-export bug that was reported on Friday and no longer seeing it
- Opened up refactoring/message tweak PR for "Waiting for refresh / Last refresh"
- Looked into reply ordering issue: https://github.com/freedomofpress/securedrop-client/issues/653
- Created two issues for https://github.com/freedomofpress/securedrop-client/issues/799#issuecomment-590589872

*Today:*
- Will review Nick's draft PR on ^^
- Will start #604
 
*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*
- Reviewed and merged prod RPMs (template, dom0 salt config)
- Reviewed and merged SD core upgrade boxes for 1.2.1
- Reviewed SDW whitepaper draft
 
*Today:*
- More onboarding of new staff member, ping for review
 
*Blockers or Asks:*
 - Noticing high error rates on GitHub, CI integrations slow (no action required, just be patient)
 
# Erik
 
*Yesterday:*
- Provided feedback/edit suggestions on Qubes fundraising proposal
- Pulled some metrics, incl. SecureDrop metrics (TK in a bit); helped w/ slides for workstation update
- UX check-in w/ Nina re: sources without keypairs (elevated because of https://github.com/freedomofpress/securedrop-client/issues/803 )
 
*Today:*
- After meetings, focus on docs & testing in Qubes
 
*Blockers or Asks:*
- Need resolution on #803 above, added to discussion points
 
# Jen
 
*Yesterday:*
- looks like prod debian releases were deployed to apt.freedom.press without issue
- did a couple rounds of review/testing of 666 (full export USB and print), and merged
- approved johns PR on RM guide updates
 
*Today:*
- edits to workstation slides for staff meeting
- https://github.com/freedomofpress/securedrop-workstation/pull/468 - if full testing is needed can run through this afternoon, else can approve more rapidly based on visual review
- since we're posting a blog tomorrow announcing the pilot then i probably will spend a couple of hours this afternoon on that and incorporating final whitepaper edits, most feedback incorporated so far (but not final edits from mickael and ro yet)
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- finished RM doc changes
- #803 (replybox¸ awaiting source action, etc.)
- reviewed client functional test bash script
 
*Today:*

- #797, deletion race
- review #5143, staging data from backup
 
*Blockers or Asks:*

- none
 
# Kev
 
*Yesterday:*
- Worked on #5143, PR to import staging data
- Reviewed Jen's whitepaper, added comments on Slack
 
*Today:*
- Workstation PR, ran into updater issuers
- More QA docs

*Blockers or Asks:*
Feedback on #5143 as discussed
 
# Kushal
Time off
 
# Mickael
 
*Yesterday:*
- Cont'd work on prod endpoint release
 
*Today:*
- ^^
    
*Blockers or Asks:*
Review as discussed

# Nicholas

* Today: *
  - Finished off functional tests. See #788 for details. Feedback welcome. Thanks John for the bash/Makefile patch (included in the PR).
  - Addressed conversation-out-of-order problem (#653) with spike-y PR at #818 -- feedback welcome. I need to add unit tests and confirm my approach is OK (basically, we need to make a decision on how to order failed or pending replies -- my initial solution in the PR is to always put them last in the conversation). I notice the update_conversation method could do with some refactoring.
  
* Blockers or asks: *
  - Feedback on #818/#653
  - I'm not working tomorrow because I'm giving training to some UK Government Java devs in the joys of Python. Will be working Thursday and Friday.
  - Happy pancake day..! (Go look it up) :-)
 
# Nina
 
*Yesterday:*
- Investigate missing keypair issue
- Updated dom0
- Worked w/ colleague to get download on user research practices in preparation for pilot

*Today:*
- Excited to review new print/export functionality
- More updater UX    
*Blockers or Asks:*
None except for dead mice

# Ro
 
*Yesterday:*
- Support comms/regular meetings 
- DST standup
- IVF
- whitepaper feedback for Jen
 
*Today:*
- Meetings (standup, staff, pre on-site checkin, DST)
- Quick poking at another "IVF", see Wire
- Goal for myself to finish info package *today* or else
- Qubes/Workstation updater stuff in background
    
*Blockers or Asks:*
- Might ask for help on Slack documenting workstation updater issues        
      