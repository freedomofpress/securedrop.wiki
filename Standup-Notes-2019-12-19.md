Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal (async), Mickael, Nina, Ro
 
# Topics and Call-outs

- Pre-holiday reminders
  - Erik off tomorrow, back on 1/7
  - Not on any sprint until the 8th - cards can be pulled directly from the relevant backlogs, with priority on workstation pilot requirements

- UX mtg coming up, packed agenda here: https://github.com/freedomofpress/securedrop-ux/wiki/Meetings

- (If we have time) Quick check-in on proposed rename operations
- (if we have time) potential apparmor-related fire
# Allie
 
*Yesterday:*
- Ran through Mickael's test plan for AppArmor and approved, was merged this AM
- Reviewed and merged John's PR for adding source deletion to the queue
- Reviewed and merged Jen's export refactoring PR
- While working on printer preflight checks, noticed a bug with printing a PDF & TXT files

*Today:*
- Attend UX meeting
- Repro John's finding on Qubes mouse pointers not displaying in the client or for any other application
- Continue work on printer preflight checks
- Poke at #415 (mouse pointer changes)
 
*Blockers or Asks:*
None
 
# Conor
 
*Yesterday:*

- valid-until is live on apt-test
 
*Today:*
- SDW review
- non-SD infra/web tasks
 
*Blockers or Asks:*
- mickael: let's coordinate review on SDW, there are some overlapping changes
- monitor for apt-test package publishing (significant backend logic changes)
 
# Erik
 
*Yesterday:*
- Discussions with Nina re: sync behavior (do we need user-initiated sync, and if not, what does that mean for the client UX?), renaming
- Prep for last interviews before the break
- A bit more contract back and forth
 
*Today:*
- Heavily booked today for final check-ins before the break + interviews
- Cont'd poking at core/workstation backlogs; may take a quick look at Nick's PR
- If time allows and we have consensus: poke at starting a rename branch in Qubes

*Blockers or Asks:*
Pls come to UX meeting today if you have opinions about the issues mentioned in the agenda: https://github.com/freedomofpress/securedrop-ux/wiki/Meetings
 
# Jen
 
*Yesterday:*

- made some changes to sdexport refactor thanks allie for the comments and review
- reviewed securedrop-proxy bug fix and test improvements from john
- took a look at the reprepro changes for apt-test (even if we disable the client nightly we'll leave the others going)

*Today:*

- started working on this entropy investigation issue
- meetingful day but happy to review any print related stuff that comes in
- proxy tooling PR
- also that qubes fresh install 4.0.1 pr 
 
*Blockers or Asks:*
none
 
# John
 
*Yesterday:*

- Reviewed https://github.com/freedomofpress/securedrop-workstation/pull/379
- https://github.com/freedomofpress/securedrop-client/pull/674/
- small tooling PR for securedrop-proxy
 
*Today:*
 
- took a look at Nick's pointer, etc. PR but nothing works on my Qubes machine, so of course this couldn't either
- AppArmor reviews/fixes?

*Blockers or Asks:*

- None
 
# Kev
 
*Yesterday:*
- Reviewed and approved community PR for confirmation message on config changes
- Poke at SSH timeouts issue

*Today:*
- Cont'd on ^^
- Review `/generate` PR
 
*Blockers or Asks:*
None

# Kushal
 
*Today:*
 - Updated https://github.com/freedomofpress/securedrop-workstation/pull/381 based on feedback and tests are finally passing agin :)
 
*Tomorrow:*
- As things/reviews come
 
*Blockers or Asks:*
- None
 
# Mickael
 
*Yesterday:*
- Reviewed and re-reviewed v3 PR, a couple of final comments that should be addressed

*Today:*
- Follow-up with AppArmor issue    

*Blockers or Asks:*
None

# Nicholas

*Today*
 - Wrote up my experience of `make all` with a suggestion. YMMV.
 - Ordered extra memory for my laptop. ;-)
 - Finished setting up my local dev machine's dev environmnet for sd-client. This was way too easy after yesterday's adventures with Qubes.
 - Coded up a bunch of UI changes referenced in https://github.com/freedomofpress/securedrop-client/issues/415 (see my commentary therein), which I submitted as PR https://github.com/freedomofpress/securedrop-client/pull/675.

*Tomorrow*
 - That's it for me until January. Seaason's greetings to you all and here's wishing you a flourishing 2020.

*Blockers or Asks:*
 - Feedback welcome on the PR, especially from Nina. I'm always happy to receive, and accomodating of, suggestions and corrections. :-)
 
# Nina
 
*Yesterday:*
 
*Today:*
- Showing some ideas at UX mtg & look forward to checking out Martin's work
- Pow-wow w/ Allie on Nick's #415 PR
- Offline after that
    
*Blockers or Asks:*
 
      