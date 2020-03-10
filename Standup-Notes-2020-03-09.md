Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Mickael
 
# Topics and Call-outs
- check in on Qubes updater upstream activity
- next workstation release

    - tomorrow AM provided we can get some bugfixes in today?

    - Jen to drive release (RPM+Debs), Kev to approve


# Allie
 
*Yesterday:*
- PR so we don't delete entire source widget list every time we update -- will improve performance for long-running clients, might resolve UI flicker issue
 
*Today:*
- Review UI freeze PR by Nick
- Review https://github.com/freedomofpress/securedrop-client/pull/887
- Investigate a crasher

*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*
PTO on Friday
 
*Today:*
- Merging approved https://github.com/freedomofpress/securedrop-workstation/pull/488 (to rebase 487)
- Addressing review comments on https://github.com/freedomofpress/securedrop-workstation/pull/487
 
*Blockers or Asks:*
- Ping for review on https://github.com/freedomofpress/securedrop-workstation/pull/489

    - Action: Kev to take staging/prod setup

    - Action: Conor to run "dev" portion of test plan

 
# Erik
 
*Yesterday:*
(Friday)
- SD support, pilot comms
- QA, verified a couple of issues found in John's QA run:
    - (RB) File not deleted on disk if deleted via JI: https://github.com/freedomofpress/securedrop-client/issues/892
    - (RB) Syncing an unstar action performed via the JI results in DB lock error: https://github.com/freedomofpress/securedrop-client/issues/888
    - New file widget not created for upload after a file deletion via JI: https://github.com/freedomofpress/securedrop-client/issues/891

*Today:*
- SD support, pilot comms
- More QA & docs as time allows
 
*Blockers or Asks:*
None

# Jen
 
*Yesterday:*
- Merged/reviewed/tested two fixes in client land
- Figured out why we can get these RuntimeError crasher bugs, first fix here https://github.com/freedomofpress/securedrop-client/pull/887
 
*Today:*
- Working on remaining two crasher bugs: https://github.com/freedomofpress/securedrop-client/pull/890
- reviews in my court
- getting up first round of release PRs towards EOD - might do package build tomorrow first up AM
 
*Blockers or Asks:*
- none
 
# John
 
*Yesterday:*

- qa/review
 
*Today:*

- review (#840, text wrapping)
- with any luck, some programming :^)
 
*Blockers or Asks:*

- None
 
# Kev
 
*Yesterday:*
(On-site, travel)
 
*Today:*
- Catching up on comms, SD support
- Qubes prod install
- securedrop-admin uninstall
 
*Blockers or Asks:*
None
 
# Mickael
 
*Yesterday:*
(Friday)
- Reviewed #487
- Opened #489
- Reviewed sd-proxy template change, will merge
 
*Today:*
Follow-up on ^^
    
*Blockers or Asks:*
None

# Nicholas

* Today: *
  - Responding to feedback on PR #870 (blocked UI)
  - Fixed up hover related changes to the star button in PR #872.
  - New PR #894 to fix #847 (no sources selected info screen). This was an exercise in Qt/CSS/HTML frustration and so doesn't quite look right. Feedback please..! (I've added a reference to the capabailities Qt has in this regard, so we don't specify things that'd be impossible to implement.)
  - Currently finishing off work on #869 (width of source items in UI).

* Blockers or Asks: *
  - @Nina please check the PRs above and feedback. ^^ Thank you... :-)
  - I'll keep plugging on with the UI polish tickets.
  - Or else please suggest a priorty order for a TODO list. Thank you..!
 