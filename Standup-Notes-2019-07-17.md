Participants (alphabetical): Allie, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro

# Topics and Call-outs
- Heads up: Advisory re: Tails 3.15 going out shortly
- CI client failures -- resolved by Kushal/Jen this AM

# Allie

*Yesterday:*
- Testing Mickael's SDW fix (PR #289), unblocked me for now, am now able to run the client and see decrypted messages

*Today:*
- Investigating issue with encrypting replies on Qubes (TypeError). Maybe source keys not getting imported correctly into sd-gpg?
- Want to fix SSH with local SecureDrop install, if time allows
- If any time left, maybe work on network error issue

*Blockers or Asks:*
Help from John appreciated re: SSH

# Conor

Traveling

# Erik

*Yesterday:*
- Started on source UI changes per Nina's spec. Note: a lot of CSS is shared, so will have to examine if we're comfortable applying updates across the board, or want to explicitly decouple
- Imported pending directory submissions into Redmine, started on processing them
- Created first report of which SecureDrops use which language, based on new metadata issue, noticed a lot of duplicate en_US and filed issue about that
- Advisory for Tails 3.15 issue
- Export ticket refactoring. New https://github.com/freedomofpress/securedrop-workstation/issues/290

*Today:*
- More work on Source UI
- Post advisory
- Docs review for Ro's Redmine updates as warranted
- Cont'd work on fleshing out export issue as time allows

*Blockers or Asks:*
- None

# Jen

*Yesterday:* (At tor dev meeting all last week, will share some report backs tomorrow in eng meeting)

*Today:*

- Catching up on any happenings I missed while out
- prepare PR for https://github.com/freedomofpress/securedrop-client/issues/467 ? (checking that no one is working on this)
- review Allie reply PR if ready unless someone else is workin on it?
- Writing up draft v3 onion service migration plan for discussion tomorrow in eng meeting - we had a session about this at the tor meeting, see https://trac.torproject.org/projects/tor/wiki/org/meetings/2019Stockholm/Notes/v2tov3onions if you're curious
- else, start on priority queue in client

*Blockers or Asks:*

- None

# John

*Yesterday:*

- didn't get dh-virtualenv PR files because of missed testinfra failures; almost done, again
- trying to review https://github.com/freedomofpress/securedrop-workstation/pull/283; hit Qubes tarpit

*Today:*

- finishing dh-virtualenv PR, for real
- finishing #283 review
- filing LM/i18n docs change issues
- hopefully, https://github.com/freedomofpress/securedrop-client/issues/369
- SSH help as needed

*Blockers or Asks:*

- None

# Kev

*Yesterday:*
- Reviewed John's PR for i18n tool, added feedback for that
- Started testing SecureDrop Workstation print

*Today:*
- A bit support catch-up, figuring out root cause of issues
- Continue on print/export PR

*Blockers or Asks:*
None

# Kushal
 
*Today:*
 - Catching up with comms
 - Created https://github.com/freedomofpress/securedrop-client/pull/479 to solve core dumps on securedrop-client CI
 - l10n review meeting
 
*Tomorrow:*
 - Pick up reviewing dh-virtualenv PR from John
 
*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
- Worked on debugging issues others were having with SecureDrop Workstation -- thanks to Allie/John for review
 
*Today:*
- Reviewed Kushal's core dump PR, seemed to work as expected
- Going back and forth with Allie on reply bug issue
- sd-svs dev env setup
    
*Blockers or Asks:*
https://github.com/freedomofpress/securedrop-workstation/issues/264
 
# Nina
 
*Yesterday:*
- Print/Export things

*Today:*
- Print/Export things — prep for tomorrow's UX meeting
- Skeleton things — prep for tomorrow's UX meeting
- Nag team wrt follow-ups from last week's UX meeting
- Meet w/ Shelton/Erik wrt Source UI research (woo!)

*Blockers or Asks:*
Nope!

# Ro

*Yesterday:*
 
*Today:*
- 50% time for now, Monday/Wednesday/Thursday
- Updating Redmine docs
    
*Blockers or Asks:*