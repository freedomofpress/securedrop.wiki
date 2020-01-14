Participants (alphabetical): Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

- Killing old stretch jobs -- it shall be done
- Reminder: Code walkthrough after standup (12:30 eastern), focusing on queue architecture in the client
- nullcon.net wants to arrange a hackathon during main conference 6-7th March, they want to have a few SD issues which people can work on. Micah and I will be there. (kushal)

# Erik
 
*Yesterday:*
(Friday)
- Writing heavy day, focused on FPF strat plan & blog post for the SecureDrop Workstation Pilot
- Light collab on docs outline with Kev
- Hiring
- VM renaming PR, left some notes in https://github.com/freedomofpress/securedrop-workstation/issues/285 - see question by Nina

*Today:*
- Hiring
- Meeting heavy day; will aim on getting draft PR up for ^^ 
 
*Blockers or Asks:*
Comments on rename issue

# Jen
 
*Yesterday:*

- wrote script for bumping rpm dom0 version over in securedrop-workstation, thanks for review kushal
- wrote job for running rpm builds nightly (uses the version script above), pinged C cos i want to explain to him synchronously, then will commit the first rpm and otherwise should be ready to go
- started cookin the RM guide, which is in a ticket, feel free to drop stuff in here if you are workin on release mechanics
 
*Today:*

- might peek at the git lfs PR
- gonna focus on updater next, workin on what the behavior should be for the 5 day update case so I can provide feedback to will.

*Blockers or Asks:*

- none
 
# John
 
*Yesterday:*

- reviews (mostly rsyslog)
- qubes staging env for API timing
 
*Today:*

- hopefully getting API timings
 
*Blockers or Asks:*

- may ping about Qubes staging docs if I can't get it going
 
# Kev
 
*Yesterday:*
(Friday)
- Troubleshooting with Ro re: getting dev env working correctly on Macos
- More review of evilaliv3 PR, will likely need to close
- Docs planning
 
*Today:*
- Preparing securedrop-workstation-docs repo

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Removed black changes from https://github.com/freedomofpress/securedrop-client/pull/692 and updated the PR
 * Created https://github.com/freedomofpress/securedrop-proxy/pull/58 for rsyslog in securedrop-proxy
 * For https://github.com/freedomofpress/securedrop-client/pull/679 I commented with a GIF verifing that square sized SVG icons can solve our UI issue. Nina  commented that she provide new icons
 * Reviewed and merged https://github.com/freedomofpress/securedrop-client/pull/696
 * Reviewed and merged https://github.com/freedomofpress/securedrop-workstation/pull/404 for update-version.sh scrip for rpm in dom0
 * Created https://github.com/freedomofpress/securedrop-export/pull/47 for rsyslog in securedrop-export
 * Created https://github.com/freedomofpress/securedrop-workstation/pull/405 to fix #348, sd-svs private volume will be 10G and sd-log private volume will be 5G
 * Filed https://github.com/freedomofpress/securedrop-client/issues/697 seems to be duplicate, thank you Jen.
 * upcoming meetings
  
*Tomorrow:*
 - work based on feedback on the PRs
*Blockers or Asks:*
 - None

# Mickael

*Yesterday:*
(Friday)
- Worked on launcher GUI, seems to be in working condition now and provided screenshots for feedback

*Today:*
- Pushed changes for securedrop-debian-packaging repo for licensing    
- Adding tests to updater

*Blockers or Asks:*
None

# Nicholas

*Today:*
  * Worked on #685 (Scroll to bottom issue). In the end, after a bunch of investigation, this depends on #688 (see below). Commentary added to that ticket. TL;DR #685 is superceded by #688.
  * Worked on #688 (Inline conversation updates). Annotated some commentary in response to feedback from last week (thank you!). Added fix for #685 to this PR and tested the behaviour works as described in my summary at the end of the #685 ticket. Would like more feedback on this to ensure all the required behaviour is accounted for. Assuming what I've done so far works properly, I'll fix up with tests/docs/etc tomorrow morning ready for it to be merged.
  * Made a start on #135 (Latest message preview in contacts list). This is ongoing, but I'm confident I'll get it done tomorrow along with #688 above.
  * Show and tell after stand-up.

*Blockers of Asks:* 
  * Feedback on #685/#688 please. Thanks.
 
# Nina (async — reminder, I'm OOO all day... and IT'S SNOWING in Sandy!)
 
*Yesterday:*
- Posted SD-UX #94 update
- Posted #5080 addenda ask/update (`/generate` page)
- Qubes-team asks spreadsheet
 
*Today/tomorrow:*
- UX for Updater flow
- Updated eye icons for Login screen (Allie, can you or Kuslah
    
*Blockers or Asks:*
 
# Ro
 
*Yesterday:*
(Friday)
 
*Today:*
- Catching up on comms, going over DST calendar
- Poking at logout issue / broomstick icon change
- workstation docs

*Blockers or Asks:*
None