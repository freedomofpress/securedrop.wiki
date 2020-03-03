
# Topics and Call-outs

- Timing for QA kick-off & responsibilities
- Limited Support staff this week: Kev at on-site, Ro travel/NICAR 

# Allie
 
*Yesterday:*
(Friday)
- Investigating reply-related issues, intermittently noticed an issue with a reply going missing, speech bubble overlays
- Poked at how draft replies are handled
- Drafted fix for #833

*Today:*
- Client PR review as discussed
- #825 coordination with John

*Blockers or Asks:*
- Some discussion re: overlaying speech bubbles, draft reply logic

# Conor
 
*Yesterday:*
(Friday) PTO
 
*Today:*
- Staff onboarding, infra

*Blockers or Asks:*
Ping me if you need me

# Erik
 
*Yesterday:*
(Friday)
- Worked on disabling suspend/hibernate
   - disabling on lid close, was just merged via #473
   - hiding relevant menu buttons, draft PR: #475 (draft to add test plan)
- Reviewed research plan w/ Nina

*Today:*
- Follow-up on #475
- Organize next steps on news org pilot comms & research plan
- Testing & docs work as time allows

*Blockers or Asks:*
Jen, would be good to discuss research plan soon
 
# Jen
 
*Yesterday:*

- Friday did a bunch of review in securedrop-client
- Spent the evening setting up a https everywhere ruleset channel for securedrop since tor has been asking us about this
 
*Today:*

- First up im testing mickael's 3 PRs into export, workstation, debian-packaging
- Then next i'm going to go back over to securedrop-client and help with what is needed there
- Once we get all the work merged in there, i will start on the releases.. but will prolly be tomorrow :-) 
 
*Blockers or Asks:*
- None
 
# John
 
*Yesterday:*
 
 - client reply problems

*Today:*

- client reply problems
 
*Blockers or Asks:*

- none
 
# Kushal
 
*Today:*
 * Reviewed and merged https://github.com/freedomofpress/securedrop-workstation/pull/473
 * Found this error dialog related to logging qrexec only once while reviewing the PR above https://github.com/freedomofpress/securedrop-workstation/issues/477
 * Started https://github.com/freedomofpress/securedrop-client/pull/822
 
*Tomorrow:*
- PR review as needed
 
*Blockers or Asks:*
None, heads up: hackathon coming up on 6th and 7th, help marking issues as "help wanted" is appreciated :)

# Mickael
 
*Yesterday:*
 - Opened https://github.com/freedomofpress/securedrop-workstation/issues/476
 - Opened https://github.com/freedomofpress/securedrop-log/issues/15
 - Worked on https://github.com/freedomofpress/securedrop-workstation/issues/455

     - Add some functional tests for mime handling: https://github.com/freedomofpress/securedrop-workstation/pull/472

    - Fix securedrop-export: https://github.com/freedomofpress/securedrop-export/pull/59

    - Fix for sd-viewer (regression it seems), as well as related to securedrop-export https://github.com/freedomofpress/securedrop-debian-packaging/pull/148

- started review of https://github.com/freedomofpress/securedrop-workstation/pull/475

*Today:*
- review of https://github.com/freedomofpress/securedrop-workstation/pull/475
- Update 455 (if changes are required)
- Review securedrop-client #823
- help cut releases ?
*Blockers or Asks:*
- None

# Nicholas

* Today: *
  - Spent a couple of hours looking into why the functional tests failed during my demo on Friday afternoon. I couldn't reproduce (they all passed). See comment on #788. I guess I should have sacrificed a chicken to the demo god[s] / deity of choice. ;-)
  - Fixed #815 via PR #838 (word wrapping in speech bubbles etc). It turns out that Python has a built in textwrap module for this..! Merged by Jen.
  - Checked out / investigated a number of issues in our backlog while looking for something to do, but once Jen arrived online she gave me more stuff.
  - From Jen's list: I managed to quickly fix #796 via PR #839 (don't magically select a source on update). Ready for review.
  
* Blockers or Asks: *
  - Waiting on un-mangled SVG for #789. Nina..? :-)
  - Review / merge functional tests please, alternatively, feedback most welcome..!
  - I'll keep plugging on down Jen's list.
  - Don't hesitate to add more to my todo list as issues for me to fix/look at.
 
# Nina
 
*Yesterday:*
- Pilot research plan-a-palooza

*Today:*
- Provide SVG for Nicholas
- Cont'd research planning, otherwise non-FPF work
    
*Blockers or Asks:*
More feedback on research plan
 
# Ro
 
*Today:*
- Support comms catchup + few followup tasks
- Qubes laptop prep on multiple fronts
- Travel/conference/on-site prep
    
*Blockers or Asks:*
- See call-out re: support staff limited avail this week; DST very limited avail next week        
- I'm having trouble with workstation: make all is failing on a validation task (l.110 in validate_config.py). I may nuke.  