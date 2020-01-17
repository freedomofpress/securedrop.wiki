Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs
* Nick to go first, because early logout
- UX mtg agenda
  - Print video not quite done yet
- Qubes issues spreadsheet »»» https://docs.google.com/spreadsheets/d/1Qik969rpj7eZn-rHaEbHxAANhwq5kN76FuXBwVvl8jY/edit#gid=0
 
# Allie
 
*Yesterday:*

    reviewed the 3 prs that nick made and requested changes

    ran into an issue while testing print: https://github.com/apple/cups/blob/master/ppdc/ppdc.cxx#L354 which is causing the prints to fail... still investigating

    continued working on #666 and not finished making videos (need to delay sharing them for now sadly unless i wake up and solve everything first thing in the morning)

    securedrop-export #48 is ready for review after the gitlfs ci fix goes in

 
*Today:*
 - cont'd on ^^ and also re-review https://github.com/freedomofpress/securedrop-client/pull/679 and https://github.com/freedomofpress/securedrop-client/pull/692
 
*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*
- Minor consultation with Mickael on S3/lfs breakage
 
*Today:*
- Visual review of dom0 updater PR
- Docs repo perms review
 
*Blockers or Asks:*
- S3/lfs breakage: updates required across more repos?
 
# Erik
 
*Yesterday:*

- Tested rename PR (after visual review by Mickael) incl. package builds; was not able to find any issues. https://github.com/freedomofpress/securedrop-workstation/pull/407
- UX chat re: updater, working w/ Mickael & Nina to arrive at small incremental improvements
- Budget work
- Hiring

*Today:*

- Promote rename PR from draft
- Cont'd budget work & hiring
- Updater messaging/UX follow-up

*Blockers or Asks:*

None
 
# Jen
 
*Yesterday:* PTO
 
*Today:*
- Meeting heavy day
- Printer precheck review
- Comment on john API timing report
- Allie: still need help with that spacing thing in the Print/Export dialog which I failed at helping with before my PTO?
- next steps on rpm signing - conor want to stay after for a sec or ill just ping you async
- Review updater PR (prolly will do this towards my EOD Mickael since I know you're cookin on a few things)
- I _can_ do a bunch of client review today if needed since we have a lot in the review pile, will look towards my EOD at if anything is lingering

*Blockers or Asks:*
 
- will ping you conor re rpm signing for nightlies

# John
 
*Yesterday:*

- https://github.com/freedomofpress/securedrop-client/issues/648 -- resulted in lots of ideas for performance improvements in client and core
 
*Today:*

- finishing timings of large databases
- rsyslog
 
*Blockers or Asks:*

- none
 
# Kev
 
*Yesterday:*
- Submitted 2 small PRs (#7 and #8) in securedrop-workstation-docs repo for review. 
- Worked on workstation admin docs.
- some support tasks

*Today:*
- More workstation documentation
- The securedrop PR #4633 that I had planned to get over the line yesterday :/

*Blockers or Asks:*
- It'd be useful to have a review of known issues/limitations with workstation dev team at some point, to make sure they're captured. Doesn't need to be today tho.


# Kushal
 
*Today:*
 * Reviewed and merged https://github.com/freedomofpress/securedrop-client/pull/699 for CI changes in git-lfs
* Rebased https://github.com/freedomofpress/securedrop-client/pull/692  and force pushed
* Nina provided new icons for https://github.com/freedomofpress/securedrop-client/pull/679 they are beautiful, PR updated and ready for review
* Created https://github.com/freedomofpress/securedrop-proxy/pull/60 for CI changes for git-lfs in proxy
* Started https://github.com/freedomofpress/securedrop-proxy/issues/57 for black in CI
 
*Tomorrow:*
 
*Blockers or Asks:*
 * none
# Mickael
 
*Yesterday:*
 - Work on the updater ui/ux/strings
 - securedrop-client #699 w/ help from allie and conor to unblock ci (we didnt see this LFS error in debian packaging repo because we were using an ssh key there, overriding the default circleci deploykey setup
*Today:*
- upload the new updater screenshots to the ui ticket (the screenshots are done, need to copy from one computer to another)
- review client #703 (HTML entities escaping)
- Review updater PR (workstation #407)

*Blockers or Asks:*
None`

# Nicholas

*Today:*
  - Addressed / fixed feedback about PRs 688, 702 and 698. Thank you to those who contributed. Feel free to marvel at the spinning spinner. ;-)
  - Created PRs that address: 644, 645, 684, 695. Please review / feedback.
  - While looking into 691 I managed to bork my Qubes workstation, so trying to reproduce via a fresh Debian install. Jen de-prioritized this.

*Blockers or Asks:*
  - No blockers.
  - Ask: I'm not working on FPF things tomorrow so will be back on Monday. I'll pick up PR feedback, but if folks want to prioritise work for me, ping me on Slack before Monday..!
 
# Nina
 
*Yesterday:*
- Updater things w/ Mickael/Erik
- Sync Widget Network Status Widget things
- Zeplin audit (begun)
- SVGs to Kushal for Show/Hide password
 
*Today:*
- UX meeting fun!
- Print/Export stuff for beta + post-beta polish
- Finish Network Status things, including SVG art stuff in UX issue
- Get hand icon SVG in UX issue for Updater
    
*Blockers or Asks:*
- Nope
 
# Ro
 
*Yesterday:*
- a.m. Q&A meeting/call with students working on an internet freedom project
- misc support
- meetings
- small investigation into OSSEC alerts (request from training team)

*Today:*
- 2 DST meetings and some resulting time-sensitive tasks before EOD Friday
- did not reinstall SD workstation yesterday, will do that today
- reviewed one of kev's small ws docs PRs, quick review of the other + continue docs
    
*Blockers or Asks:*
- none but have not looked at https://github.com/freedomofpress/securedrop/issues/4952 yet        