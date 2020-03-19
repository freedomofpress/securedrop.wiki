Participants (alphabetical): Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

Workstation release & QA check-in
- Timeline for final release - aiming for final pilot release EOD Tuesday
- Jen/Mickael to drive prod release (only client package will get bumped)

# Conor
 
*Yesterday:*
- Discussed SDW 485, will use testing repos on prod install to evaluate salt fixes
 
*Today:*
- Actually performing prod install today, will document secrets handling
 
*Blockers or Asks:*
- Any docs on secrets handling yet? Planning to use Kev's suggested two-pass approach
 
# Erik
 
*Yesterday:*
- Coordinating rehearsals for remote installs
- Non-SD work & operations
- Docs follow-up
 
*Today:*
- SD support, advisory for remote work
- QA & docs
 
*Blockers or Asks:*
Will need final Jen or Mickael sign-off on advisory

# Jen
 
*Yesterday:*
- was out in the morning preparing and giving usenix talk to intel folks
- Did some review in sdclient and debugging of the func test seg fault allie hit
 
*Today:*
- gonna re-review func test branch today based on changes (if anyone else has a blocking review please also do the same)
- client release finish
- maybe work on this RM guide
 
*Blockers or Asks:*
- none
 
# John
 
*Yesterday:*

- client bugs: clearing of snippets
 
*Today:*

- client bugs
 - aiming to reproduce gpg errors where messages get stuck in skeleton mode
 
*Blockers or Asks:*

- no more bugs
 
# Kev
 
*Yesterday:*
- release close-out tasks
 
*Today:*
- finish close-out tasks
- advisory
- prod install prep
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * managed to get the client functional tests all GREEN https://github.com/freedomofpress/securedrop-client/pull/788
 
*Tomorrow:*
 * I hope the functional tests PR will get merged today, and then I will start adding more tests there.
*Blockers or Asks:*
 * Someone please review the https://github.com/freedomofpress/securedrop-client/pull/788 :D

# Mickael
 
*Yesterday:*
 - review https://github.com/freedomofpress/securedrop/pull/5166
 - Built upgrade boxes, blocked on 5166
 - reviewed/commented/suggested changes on the SD covid advisory
*Today:*
- Help w/ 0.1.3 client release
- Work on Workstation screen sharing setup
- re-review https://github.com/freedomofpress/securedrop/pull/5166
- Open PR for upgrade boxes
- Offering to review RM guide (I've been using it myself )
- Today/tomorrow AM QA as time permits (specifically mime type)

*Blockers or Asks:*
None

# Nicholas

* Today:
  - Spent some time chatting with Kushal about functional tests. He seems to have done an awesome job. Hurrah for Kushal. :-)
  - Updated code in PR #940 (active state and various spinners in FramelessDialog panes). I've added a comment in there on my progress. TL;DR all the heavy lifting is done to make it work, I'm not sure when in the state changes between dialog screens to activate / deactivate the spinners. The Zeplin for the print dialog doesn't reflect what's currently in master, so it's hard to know what/where to change.
  - For the remainder of the day I'll catch up with folks and / or start next UI polish things. I'll try to follow John's suggestion on #896 (gnupg related collywobbles). ;-)

* Blockers / asks:
  - None
 
# Nina
 
*Yesterday:*
- Major edits to pilot research plan
- Begin Wagtail survey stuff
 
*Today:*
- Costco run!
- Moar Wagtail
- SimSec UxR, most of the afternoon
    
*Blockers or Asks:*
Discuss 940 with Erik and Nicholas... and mebbe Allie?
No more spinners, I promise! :)
 
# Ro
 
*Yesterday:*
 - all the meetings: standup, traffic, 2 audit-related meetings
 - few support queries + worked on SecureDrop remote advisory

*Today:*
 - cleaning up old Redine tickets - sorry for the notifications
 - Tested SVS2 provisioning steps in wfh doc, a few additional comments
 - contracts meeting with R & E
 - audit report-out
 - support tasks as needed
 - When the SD remote advisory is out, will follow up with orgs who have specifically requested information 
 
*Blockers or Asks:*
- No merge authorization in sdws docs repo anymore?        
      