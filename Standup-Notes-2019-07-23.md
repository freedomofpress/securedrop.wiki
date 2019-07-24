
Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro

# Topics and Call-outs

- Support sync is happening at the scheduled time
- State of test pararellization

# Allie

*Yesterday:*
- Client meeting around developer agility in Qubes
- Reviewed and tested priority queue PR
- Reviewed SecureQLabel PR
- Investigated network error handling and realized that we should work on pausing queues first

*Today:*
- Pause and resume queue implementation
- Finish priority queue test

*Blockers or Asks:*
- None

# Conor

*Yesterday:*
- Review of John's py3 PR, dh-virtualenv packaging strategy
- Built new CI box for SD (related to py3 PR)
- Discussed Qubes dev workflow for Client work

*Today:*
- Updating discussion of Qubes dev workflow (relevant points of update for tagging strategy)
- Update ticket describing Qubes dom0 tooling (streamline cronjob)

*Blockers or Asks:*
- Monitor SD CI for box-related errors; Mickael see:
    - https://github.com/freedomofpress/securedrop/pull/4636
    - https://circleci.com/gh/freedomofpress/securedrop/31367

# Erik

*Yesterday:*

- Started on sprint prep
- Started on Transfer Device docs updates; blocked on resolution on key workflow question (-> support sync)
- Bits of SD support coordination w/ Ro

*Today:*

- Finish up sprint prep
- Prepare a couple of design revs for comparison in UX meeting
- SD support as above

*Blockers or Asks:*

None other than transfer device discussion

# Jen

*Yesterday:*

- Finished priority queue implementation + tests, in PR https://github.com/freedomofpress/securedrop-client/pull/486
- Implemented the "center popups" UI changes, I think I got them all (it was a quick one) https://github.com/freedomofpress/securedrop-client/pull/487

*Today:*

- Jen review Tor CI change
- Morning block of meetings
- Afternoon will peek at test changes in securedrop core and see if I can help there

*Blockers or Asks:*

None

# John

*Yesterday:*
- Finish SecureQLabel
- Review Source UI changes
- dh-virtualenv changes

*Today:*
- Figure out how to structure tarball for dh-virtualenv packaging changes

*Blockers or Asks:*
- Cont'd discussions with Conor & Kushal re: tarball strategy

# Kev

*Yesterday:*

- Worked on module version of send-to-usb script, have WIP PR on securedrop-export repo
- Updated securedrop-debian-packaging PR for above, based on Mickael's feedback
- Small amount of support comms.

*Today:*

- Continuing fixes to securedrop-export module, more support comms, taking another look at John's translator credits tool.

*Blockers or Asks:*

None.

# Kushal
 
*Today:*
 - Reviewed and merged https://github.com/freedomofpress/securedrop-client/pull/487
 - Resumed reviewing python3+dh-virtutalenv debian package building PR
 - Meeting with conor to discuss the packaging PR ^^
 - Fixing the wheels docs PR (will push the changes in the morning).
*Tomorrow:*
 - Wheels docs PR
 - dh-virtualenv PR review
*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
- Helping Kevin with export packaging, seems to largely be working
 
*Today:*
- Cont'd on ^^
- CI review per Conor's request
- May open PR for error codes for securedrop export
    
*Blockers or Asks:*

# Ro

Not working today