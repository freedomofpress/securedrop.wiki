Participants (alphabetical): Allie, Erik, Jen, John, Kevin, Kushal (async), Mickael, Nina, Ro

# Topics and Call-outs

Release update
Translation status
- We're good except Arabic, need some reviews in German, Dutch, Swedish
- Installer issue: https://github.com/freedomofpress/securedrop/issues/5047

Client sync topics later today
- Network error handling - remaining goal for beta

# Allie

*Yesterday:*
- QA with Ro
- Reviewed Mickael's bug fix to get the client working with a different version of pyqt than we use in dev (so that it can work on Buster)

*Today:*
- Review Jen's Export PR
- Address PR review comments for Printer PR

*Blockers or Asks:*
- None

# Erik

*Yesterday:*
(Wednesday)
- Mozilla grant report
- Updating user stories for workstation

*Today:*
- Prep release comms/docs
- Review German translations
- Some non-SD work (fundraiser prep)

*Blockers or Asks:*
None

# Jen

*Yesterday:*

On pto thus/fri bc thanksgiving

*Today:*

- reviewed oqubeslogging changes, and implemented the remaining item, which kushal merged, so we are done there and onto packaging
- trying to provision one laptop on johns pr so we can file upstream the usb widget issue - maybe would be good to merge with a known issue cos we have a lot of wip in the workstation
- also on a SECOND qubes laptop have been testing buster workstation - i'm still seeing concurrent.futures as not installed in the base template so i'm pretty confused why this is working since my understanding is that salt uses python 2. debugging in progress

*Blockers or Asks:*

- none

# John

*Yesterday:*

*Today:*
- Fix nightly builds PR: https://github.com/freedomofpress/securedrop-debian-packaging/pull/101
- Translations coordination

*Blockers or Asks:*
Swedish/Dutch review help appreciated

# Kev

*Yesterday:*
- QA

*Today:*
- Review Mickael's conclusions in https://github.com/freedomofpress/securedrop/issues/5040
- Release tasks

*Blockers or Asks:*
None

# Kushal
 
*Today:*
- Tested fresh installation over NUC5 and VM (a few times).
- Updated oqubeslogging based on feedback
 
*Tomorrow:*
 
*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
- Further review of Conor's make clean PR https://github.com/freedomofpress/securedrop-workstation/pull/351
- Update template to buster PR ready for review https://github.com/freedomofpress/securedrop-workstation/pull/352 (requires merge of #351)
- Reviewed/approved export test PR https://github.com/freedomofpress/securedrop-export/pull/31
- non-sd tasks

*Today:*
- assist Allie with print integration testing/review
- Update builder first thing tomorrow for release
- Other PR review ?: https://github.com/freedomofpress/securedrop-export/pull/32

*Blockers or Asks:*
None

# Nina

*Yesterday:*
- Fundraising stuff for FPF
 
*Today:*
- Maybe send fail messaging, print
    
*Blockers or Asks:*
 
# Ro

*Yesterday:*
- rc2 QA - see https://github.com/freedomofpress/securedrop/issues/5047
 
*Today:*
- (around for beginning of standup, then meeting conflict)
- support comms and 2 DST meetings, a bit of DST planning re: our client triage/workflow
- rebuild admin ws/finish final couple rc2 tests/available for qa as required
   
*Blockers or Asks:*
- None :)