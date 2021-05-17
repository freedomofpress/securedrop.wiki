      
SecureDrop Daily Standup
 
This pad is initialized daily from a template: https://pad.riseup.net/p/SecureDropDailyStandupTemplate
All notes are posted here by EOD pacific time: https://github.com/freedomofpress/securedrop/wiki/Standup-Notes
 
Timebox: 30 minutes
Three questions:

    What did you do yesterday / most recent work day?

    What are you planning to do today?

    What blockers, if any, do you anticipate?

 
Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Mickael, Ro

# Top priorities

1) Complete first iteration of Safe Deletion for SecureDrop Client 

2) Complete deliverables for SecureDrop 1.8.2, test them, and issue a point release

3) Update TemplateVMs to Fedora 33

# Topics and Call-outs

## 1.8.2
QA matrix: https://docs.google.com/spreadsheets/d/1s8V0MZH6O3isjS_7p9wS8lzuO5YYaiNI2x7eHrNhYJE/edit#gid=373736950

Ensure securedrop-ossec-server postinst configures smtp_generic_maps: https://github.com/freedomofpress/securedrop/pull/5937

Deferring to release to 5/18 to allow for some additional investigation by Mickael/Allie


# Allie
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Conor
 
*Yesterday:*
- Reviewed and merged new logging changes for SDW

*Today:*
- Resuming F33 upgrade debugging in https://github.com/freedomofpress/securedrop-workstation/pull/695
- Early logout for me today, PTO till Monday
 
*Blockers or Asks:*
 
# Erik
 
*Yesterday:*
- Docs for 1.8.2 release
- Hiring (Internews/SecEng prep)
 
*Today:*
- 1.8.2 comms
- Hiring (Ops Assistant/SecEng prep)
- May poke at https://github.com/freedomofpress/securedrop/issues/5832 (file included in package that shouldn't be) if time permits
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*
 
*Today:*
Release fun / entropy PR
 
*Blockers or Asks:*
 
# Kev
 
*Yesterday:*
 
*Today:*
Will review OSSEC PR
 
*Blockers or Asks:*
Builder PR review would be appreciated - John will take a look
 
 
# Mickael
 
*Yesterday:*

*Today:*
 
*Blockers or Asks:*
 
# Nina

*Yesterday(ish):*
- Safe Delete review with Erik
- Iteration towards team meeting, today

*Today*
- Early AM, finish prototype work for 11am team meeting
- Safe delete team meeting

*Blockers or Asks*
Safe Delete Team: Review agenda for today—and if interested, what I reviewed with Erik earlier this week. Prototype for today, I will include on this doc closer to 11am. https://docs.google.com/document/d/124qez9JLsNXlx5v6z5oLFYNxtb6afzh1vYKaCloehEI/edit?usp=sharing
 
Today's meeting will be a bit time constrained, so if background is desired on why we're looking at what we are today, reviewing what I'd previously shared with Erik may be helpful.
 
# Ro
 
*Yesterday:*
- support, meetings

*Today:*
- docs, support, prospective SD meeting

*Blockers or Asks:*
- *Ask*: 2 onion names ready for signing/rule gen: https://github.com/freedomofpress/securedrop-https-everywhere-ruleset/pull/53 - Mickael may be able to take a look
    