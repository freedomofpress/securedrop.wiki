Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal (async), Mickael, Nina, Ro
 
# Topics and Call-outs

- CI failures in client repo
  - Allie may look into fix PR as stretch goal, but CI should be succeeding in `master` right now

- Updater behavior & UX discussion

# Allie
 
*Yesterday:*
 - Continued to work on #666 in securedrop-client and opened #48 in securedrop-export

*Today:*
 - Work on fixing issues in #666 found while testing in Qubes
 - Review download/decrypt activity indicator PR: https://github.com/freedomofpress/securedrop-client/pull/702
 - Inline conversation updates: https://github.com/freedomofpress/securedrop-client/pull/688

*Blockers or Asks:*
 - Having an issue in #666 with layout adding extra space when calling Qt's adjustSize function on dialog widget, curious if anyone has time to look at it, also will write up the issue in github eventually if we want to move forward with #666

# Erik
 
*Yesterday:*
- UX discussion re: print dialogs, updater (see above)
- Cleanup of rename draft PRs, opened dependent PRs into other repos, cross-linked from main one: https://github.com/freedomofpress/securedrop-workstation/pull/407
 
*Today:*
- Cont'd on ^^
- Hiring & non-SD work
- Poke at DrG's PR: https://github.com/freedomofpress/securedrop/pull/5096
 
*Blockers or Asks:*
Would be good to pair w/ a maintainer on #407 to get it over the finish line
 
# Jen

PTO
 
# John
 
*Yesterday:*

- PTO
 
*Today:*

- Finishing API timing
- working on rsyslog options
 
*Blockers or Asks:*

- None
 
# Kev
 
*Yesterday:*
- researched test plan management options for workstation manual testing (looked at KiwiTCMS and Nitrate (former is forked from latter)
- support call
-(AM today) merged https://github.com/freedomofpress/securedrop/pull/5094, https://github.com/freedomofpress/securedrop-workstation-docs/pull/1
- Added CI linter to securedrop-workstation-docs
 
*Today:*
- Writing workstation admin documentation
- Workstation test plan if time allows
- (stretch) picking up https://github.com/freedomofpress/securedrop/pull/4633
 
*Blockers or Asks:*
Let's talk about how to handle issues that come up in the pilot in docs
 
# Kushal
 
*Today:*
 * Reviewed https://github.com/freedomofpress/securedrop-workstation/pull/396/
 * Updated https://github.com/freedomofpress/securedrop-client/pull/692
 
*Tomorrow:*
 * More updatates of PRs based on feedback
 
*Blockers or Asks:*
 * none 

# Mickael
 
*Yesterday:*
- Addressed comments on updater
- Reviewed PR #405 to increase volume sizes for logs
 
*Today:*
- Look at rename PR, Allie's export PR
- Poke at https://github.com/freedomofpress/securedrop-export/pull/48
    
*Blockers or Asks:*
None

# Nicholas

*Today:*

  * Finished the tests for PR (https://github.com/freedomofpress/securedrop-client/pull/688) which does the inline updates of conversation items. This is **ready for review** / merging. Happy to change anything folks need me to.
  * Created a PR (https://github.com/freedomofpress/securedrop-client/pull/702) to address first pass at download indicator for the file widget. Please see the questions I've added to this PR. FYI - I started with one approach (adding QImages to the "dom") but scrapped that for just updating the QPushButton icon to the relevant state when download commenced. It's a *really* simple solution.
  * Quick investigation of https://github.com/freedomofpress/securedrop-client/issues/691 -- cannot reproduce. :-/

*Blockers or Asks:*
  * None - will just chug down the sd-client backlog for this sprint unless folks have other suggestions.
 
# Nina
 
*Yesterday:*
- Updater stuff
- Review print/export things
 
*Today:*
- Network/sync-widget-area stuff
- Updater updates
    
*Blockers or Asks:*
- Chat with Nicholas about art for animations!
- Possible to see Print in action? Either as recorded video or cell-phone GMeet video.
 
# Ro
 
*Yesterday:*
 - SD workstation docs
 - misc support tasks, misc DST comms/followup
 - connecting DST with some partner orgs re: RightsCon
 - SD evening meeting (thank you Kev for running point!)

*Today:*
- misc support tasks
- followup on yesterday's meeting
- possibly reinstall SD workstation from scratch
- SD workstation docs (afternoon)
    
*Blockers or Asks:*
- none!      