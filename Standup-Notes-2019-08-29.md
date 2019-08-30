Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kushal, Nina, Ro

# Topics and Call-outs

- Reminder: Feature & string freeze EOD today, individual must-do changes can still be backported if they don't touch UI strings

- alt-svc testing
  - GET /.well-known/http-opportunistic (related? why not in RFC7838?)  <-- does it happen on develop? 
  - Source error: "Request exceeded the limit of 10 internal redirects due to problematic configuration error" <--- <- does it happen on develop? 
  - "h2=" may require https://httpd.apache.org/docs/2.4/mod/mod_http2.html <-- http/1.1
  - debugs in tor may enable confirmation of service choice

- Next steps: Conor to enable debug logging in Tor to confirm where connections in logging, Jen to do additional testing

- For brief team review after standup: milestone language for new grant application

# Allie

*Yesterday:*
- Tweaked pausing the queue PR
- Worked on export GUI

*Today:*
- cont'd work on export

*Blockers or Asks:*
None

# Conor

*Yesterday:*
- Submitted user-messaging basics PR https://github.com/freedomofpress/securedrop/pull/4718 (blocked by alt-svc PR)

*Today:*
- Review of alt-svc PR https://github.com/freedomofpress/securedrop/pull/4715 

*Blockers or Asks:*
- Aiming for more intensive testing of alt-svc, not convinced it's working

# Erik

*Yesterday:*
- Final tweaks to branding guide, first round of 1.0.0 messaging
- Regression testing of Source UI and Journalist UI, submitted a couple of small fixes

*Today:*
- Send 1.0.0 messaging
- SD Support: contract work, Salesforce planning mtg
- Back to Source UI user test prep

*Blockers or Asks:*
- None

# Jen

*Yesterday:*

- finished testinfra tests (still didn't solve that problem but will deal with it after 1.0.0 merge window is done) alt-svc PR up
- merged deletion PR after john figured out the issue
- rebased my deletion PR on top of the changes from john's and the changes from corbin's migration
- currently reviewing kushal's sdconfig PR

*Today:*

- review 1.0.0 messaging, review some other contract stuff
- finish kushal sdconfig PR
- got two PRs working their way through review so i might need to make fixes
- see status of HTTPS sdconfig changes, try to review/finish if needed
- review/merge translation docs

*Blockers or Asks:*

- none

# John

*Yesterday:*

- Fixed deletion PR CI problem
- Updating translator docs (#4624)

*Today:*

- Reviewing https://github.com/freedomofpress/securedrop/pull/4672 (deletion PR)
- manage.py/venv test

*Blockers or Asks:*

- None

# Kev

PTO

# Kushal
 
*Today:*

- Updated https://github.com/freedomofpress/securedrop/issues/4627 based on feedback
- Pushing a new PR for #4677
- Noticed we're behind on prompt_toolkit, should update as part of Python3 transition of securedrop-admin
 
*Tomorrow:*
- Cont'd on ^^ and review

*Blockers or Asks:*

# Mickael
 
PTO

# Nina

*Yesterday:*
 
*Today:*
    
*Blockers or Asks:*
 
# Ro

*Yesterday:* 
 - Incorporated changes to SVS docs PR
 - Misc support tasks
 - Weighed in on 4700 controversy :)
 - 0.5 PTO


*Today:*
- Investigate 2 Tails issues (Nautilus file issue: https://github.com/freedomofpress/securedrop/issues/4684 and possible .xsessionrc persistence issue), try to reproduce both
- Salesforce call
- 0.5 PTO 

*Blockers or Asks:*