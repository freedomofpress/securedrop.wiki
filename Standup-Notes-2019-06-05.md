
Participants (alphabetical): Allie, Conor, Erik, Heartsucker, Jen, John, Kevin, Kushal (async), Mickael, Nina

# Topics and Call-outs

- Reminder: L10N process review will (finally!) happen tomorrow, after standup
- After standup today we'll immediately transition to reviewing export workflows for the SD Workstation

# Allie

*Yesterday:*
 - Began work on https://github.com/freedomofpress/securedrop-client/issues/389
 - Fixed some tests for: https://github.com/freedomofpress/securedrop-client/pull/395
 - Reviewed https://github.com/freedomofpress/securedrop-client/pull/398/  (pure refactor/reorganize to separate *Queue and APIJob objects)
 - Read up on export workflow https://github.com/freedomofpress/securedrop-workstation/issues/84

*Today:*
- Met with Kushal to create a plan around using the logout API in the client and SDK
- Review https://github.com/freedomofpress/securedrop-client/pull/401 (send-reply job)
- Finish https://github.com/freedomofpress/securedrop-client/issues/389 (Replace MessageSync and ReplySync with a download-and-decrypt job)

    - Meeting with Jen on moving 5-minute metadata sync to its own queue to trigger download-and-decrypt jobs

    - For now, trigger job every 5 minutes like we currently do


*Blockers or Asks:*
- None

# Conor

*Yesterday:*

- Work on SD Workstation export-to-USB review

*Today:*

- Web/Infra work

*Blockers or Asks:*
None

# Erik

*Yesterday:*

- Worked on SD User Survey, first draft ready for internal review, launch blocked on some tech fixes
- Hiring work: interview for Newsroom Services Coordinator role

*Today:*
- Export discussion and planning of prototyping w/ Nina
- Edits to survey based on team feedback, discussion of technical blockers
- Hiring work: phone screens
- SD Workstation proposal edits; Prepare update to Qubes team re: ongoing fundraising work

*Blockers or Asks:*
None

# Jen

*Yesterday:*

- PR up for reply queue: https://github.com/freedomofpress/securedrop-client/pull/401
- Some contributor reviews

*Today:*

- Gonna pick up https://github.com/freedomofpress/securedrop-client/issues/397 next (queue security issue)

*Blockers or Asks:*

None

# John

*Yesterday:*

- Get CI fixes tested, filtering appears to be working

*Today:*

- Wrap up ^^
- SD export
- maybe  mod_wsgi if time allows

*Blockers or Asks:*
None

# Kev

*Yesterday:*
- Review of #4494, changes for Tor browser
- Reviewed Jen's session fix
- Trying to get SDW up and running, Qubes fun

*Today:*
- SDW setup
- Support tasks

*Blockers or Asks:*
None

# Kushal
 
*Today:*
- Reviewed and merged https://github.com/freedomofpress/securedrop/issues/4357
- Forced pushed changes to https://github.com/freedomofpress/securedrop-workstation/pull/263 Now enabling and running the paxctl service to be sure.
- Meeting with Allie on logout endpoint for sdk and client.
- 1x1 meeting with Jen.

*Tomorrow:*
- sdk endpoint work
 
*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
- Reviewed LibreOffice SDW PR
- Added change to export flow to clean up properly
 
*Today:*
- Present export flow
- Finish export PR, re-review Kushal's changes

*Blockers or Asks:*
None

# Nina

*Yesterday:*
 
*Today:*
- Quick prep for tomorrow's UX meeting (picking back up on source UI stuff -- presenting issues I prepared for Drew, footer)
- Focus on user survey, export
- Network activity messaging spreadsheet
   
*Blockers or Asks:*
Nina