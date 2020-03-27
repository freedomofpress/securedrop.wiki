Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs

- No UX mtg today

- Release check-in
  - client/export releases in progress, at the tarball stage
  - print issues w/ Brother printer still under investigation

- Quick debrief from Mickael's install rehearsal

- qmemman findings (Marek says false indicator)

- Post-release: template consolidation start or defer?

- Brother printer owners:
  - John, Mickael, Kushal, Kevin

# Allie
 
*Yesterday:*

    Helped review and merge https://github.com/freedomofpress/securedrop-client/pull/944 and opened a couple followup scalability issues around sync timing out and taking a long time with 1000 sources

    Set up my staging instance for 1000 sources by changing the qa_loader.py script to create 1000 sources but somehow ended up with 24987 sources so nuked everything and rebuilt staging and went back to the original idea to use create-dev-data.py which worked

    Opened https://github.com/freedomofpress/securedrop-client/pull/1002 (don't allow Cancel when transferring files)

    Reviewed and merged https://github.com/freedomofpress/securedrop-client/pull/1003 (stop star hover on click)

    Reviewed and merged https://github.com/freedomofpress/securedrop-client/pull/1002 (do not show failed or draft replies in snippet)


*Today:*
  * Laserjet printer testing

    * Scalability testing

    * Investigate the UI flicker issue with the conversation widgets


*Blockers or Asks:*
 * None

# Conor
 
*Yesterday:*
- Credential bootstrapping for test install, lurking on install
 
*Today:*
- Look into libxl issue
 
*Blockers or Asks:*
None

# Erik
 
*Yesterday:*
- Lots of backlog grooming throughout day, consolidate/close many issues
- Review & tweak pilot intake survey
- Review of BIOS docs

*Today:*
- Review and finalize user research plan
- Publish intake survey
- Fill in the remaining gaps in docs
- Re-testing support portal updates, if ready to go
 
*Blockers or Asks:*
Review of intake survey by Jen and/or Mickael at some point today
 
# Jen
 
*Yesterday:*
- Worked on 944 and scalability findings, this is the highest priority at least on the client side. As I said yesterday in slack once we get some nice fixes in we can cut another release at some point next week.
- made fix for drafts appearing in snippets, that was merged thaanks

*Today:*
- Reviewed the small export change allie put up last night, put up the release PR for client, added tags in the relevant repos. Will review mickaels release related PRs. 
- Getting my PR for preventing addition of duplicated api jobs ready for review since that is one of the needed scalability fixes (given my PTO this will be next week sometime).
- I'm going to be taking tomorrow and Monday PTO. If Things Happen I'll cancel it since obviously I will be at home :-) #pandemic
- My afternoon is mostly meetings.

*Blockers or Asks:*
- none
 
# John
 
*Yesterday:*

- printer "fix"
- started on sync performance
 
*Today:*

- more printer work, apparently -- didn't work for Mickael, maybe not for Kushal?
- sync performance - https://github.com/freedomofpress/securedrop-client/issues/1009
 
*Blockers or Asks:*

- None
 
# Kev
 
*Yesterday:*
- Docs: recommended hardware / BIOS update
 
*Today:*
- Cont'd docs work
- Release-related tasks
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * to test the printer PR https://github.com/freedomofpress/securedrop-export/pull/62
   - all brother printers do no behave in the same way
   - my DCP-7065DN shows up automatically
   - details are in my comment in the review
   
* Search on the GUI testing land in Linux (specially for Qt projects) so that we can test every aspect of the tool. or in future the whole workstation.
  - will submit the write up tomorrow
* Started digging into closed issues and trying to match them against funcational tests.
 
*Tomorrow:*
 - finish off the tests+closed issues and update on the issues
 - any review as required

*Blockers or Asks:*
 - none

# Mickael
 
*Yesterday:*
 - Install rehearsal
 - Review of https://github.com/freedomofpress/securedrop-export/pull/62/files
 - Help with client 0.1.4 and export 0.2.2 releases
*Today:*
 - Review/debug https://github.com/freedomofpress/securedrop-export/pull/62/files
 - If required, more help with client 0.1.4 and export 0.2.2 releases
 - More QA
*Blockers or Asks:*
None

# Nicholas

* Today
  - Commentary on #944 and #986
  - Created PR #1013 to fix #914 (ordering of sources on update).
  - Investigated and couldn't reproduce the alignment problems mentioned in #694.

* Blockers / Asks
  - No blockers ;-)
  - Ask: stay in touch..! http://ntoll.org/contact If you're ever in the UK or at PyCon give me a kick. :-)
  - Thanks for all your help and support, it was fun and I hope I was able to help with this very important project. Best of luck..!
 