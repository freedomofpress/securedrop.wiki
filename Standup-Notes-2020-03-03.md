Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kushal (async), Mickael, Nick, Nina
 
# Topics and Call-outs

- Release & QA coordination
  - Jen is reviewing dom0 config PR
  - Mickael is reviewing packaging PRs and artifact PRs once they are up

QA today:
- Erik & John to do prod install, review test plan

- Client Sync discussion points: https://github.com/freedomofpress/securedrop-client/wiki/Tuesday-Meetings#3-mar-2020
- Heads up: Support Sync is happening at 10:30 AM PST / 1:30 PM EST, focusing on user research plan today

# Allie
 
*Yesterday:*
- Client PR review
 
*Today:*
- ^^

*Blockers or Asks:*
 None
# Conor
 
*Yesterday:*
- Recommend simpler logging config, see https://github.com/freedomofpress/securedrop-workstation/issues/476#issuecomment-593537473
- SDW updater investigation, report in https://github.com/freedomofpress/securedrop-workstation/issues/459
- SD source interface monitoring broke near end of day, Keturah disabled notifications
 
*Today:*
- Logging discussion: tracking hostnames too much code
- Fixing SD source interface monitoring
 
*Blockers or Asks:*
- Support: will pass list of SD instances in secure comms, up to y'all for outreach (~10 orgs)
 
# Erik
 
*Yesterday:*
- Work on XFCE sanitization PR, formally ready for review
- User research prep

*Today:*
- SD support, monitoring-related follow-up
- QA
- Workstation pilot outreach
 
*Blockers or Asks:*
Pls come to support sync :)
 
# Jen
 
*Yesterday:*
- Spent some time looking at the MIME type handling changes
- Tried to merge as many bug fixes as possible before this release
 
*Today:*
- Release mechanics
- Switching my Qubes laptop to prod
 
*Blockers or Asks:*
- None
 
# John
 
*Yesterday:*
 
 - finding workaround for qt widget hierarchy stylesheet application problem

*Today:*
- Qt issue investigation
- qa or reviews
 
*Blockers or Asks:*

- nothing reasonable
 
# Kev

At on-site

# Kushal
 
*Today:*
 * Created https://github.com/freedomofpress/securedrop-workstation/pull/479 (already merged thank you Mickael)
 * https://github.com/freedomofpress/securedrop-workstation/pull/482 this needs more testing and work
 
*Tomorrow:*
 - PTO and later at night travel

*Blockers or Asks:*
- Can someone please mark some issues for the hackathon on 6/7th. I will sync with the team late at my night time tomorrow
- That #482 on workstation, please have a look

# Mickael
 
*Yesterday:*
- reviewed https://github.com/freedomofpress/securedrop-workstation/pull/475
 - review/merged https://github.com/freedomofpress/securedrop-workstation/pull/479
 - released securedrop-workstation-dom0-config 0.2.2, did some very basic testing
 - reviewed/merged https://github.com/freedomofpress/securedrop-client/pull/823

*Today:*
    - further help with release
    - review https://github.com/freedomofpress/securedrop-workstation/pull/475
    - maybe https://github.com/freedomofpress/securedrop-workstation/pull/482
    - qa if time permits (unlikely until tomorrow PM)

*Blockers or Asks:*

    - Discuss logging (since i will be working on 482)


# Nicholas

* Today: *
  - Fixed up PR #805 so mouse over on download works properly. Thanks @creviera for the pointer there; see comments on the ticket for why it was missed.
  - Created PR #842 (merged) to fix #806 so the UI updates to the correct state if local copies of files are no longer available.
  - Investigated #812. See comments therein for outcome. TL;DR while niggly the reported exception doesn't appear to cause any problems. However, see screenie of slow start-up of client with 1000 sources (now issue #846)
  - Investigated #828. Also see comments therein for outcome. TL;DR - not sure what's going on here since Qt seems not to do the expected behaviour. I've suggested a work-around.
  - Thanks to Nina passing on the fixed up SVG I finished up minor changes on #789 (login screen polish) so that it's rebased and ready for review.

* Blockers/Asks: *
  - More things for my todo list please! Jen, Erik..? Keep 'em coming. :-)
  - Else I'll look into #846 (blocked UI in startup of client, mentioned above)
 
# Nina
 
*Yesterday:*
 
*Today:*
- Will join support sync for user research prep
- First pass on UX improvements for updater post-beta, filing UI polish issues
   
*Blockers or Asks:*
 
# Ro
 
In transit
      