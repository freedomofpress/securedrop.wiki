Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Mickael, Nina, Ro

# Topics and Call-outs

- Hackathon on Saturday
  - There will be a remote talk by Jen in the evening
  - securedrop.org/hackathon points to a gist that will have the basic pointers for new contributors
  - Ticket wrangling and docs updates on Thursday? a mix of _easy_ client and core issues
  - if you're interested join gitter on saturday (will find the time) and then you can take an offset day

- LFS discussion

  - Yes, let's host RPMs for the SecureDrop Workstation in Git-LFS-backed repo as well. Not strictly a blocker for Buster transition but very nice to have to improve auditability.

# Allie

*Yesterday:*
* Rebased and moved bus id fix to "ready for review"
* Responded to review comments re: proxy logging, PR merged
* Began reviewing draft-replies PR
* Reviewed tiny docs change PR and approved
* Figured out how to get focus event tests working for deeplow's PR and found a bug, asking for changes
* Created a new issue to make changes to the export script to check for MULTIPLE_PRINTERS_FOUND and NO_PRINTER_FOUND before we send a file over from the client (worked through this conceptually with Erik)

*Today:*
* Respond to review comments on bus id fix (add some docs on supported partitioning schemes after doing a little research and make a fix to our isLuks check)
* Continue reviewing draft-replies PR
* Work on implementing MULTIPLE_PRINTERS_FOUND and NO_PRINTER_FOUND check
* Client-UX demo meeting to discuss changes to the ReplyBox and pending replies
* Pilot Prep meeting

*Blockers or Asks:*
* None

# Conor

*Yesterday:*
- Non-SD

*Today:*
- Open Fedora EOL issue (F29 -> F30)

*Blockers or Asks:*
- RPM hosting for Buster migration: git-lfs > S3, change my mind
- Conor AFK remainder of the week at a conference

# Erik

*Yesterday:*
- SD Workstation pilot prep & support

*Today:*
- ^^
- UX review
- Sprint prep

*Blockers or Asks:*
None

# Jen

*Yesterday:*

- Reviewed Kushal's wheel update PR. Looked at second PR from Kushal, decided to write a PR of tests so that we can start verifying this logic without manual testing, but otherwise gonna wait for PR 1 to be merged before re-reviewing
- couple other small reviews
- Did some work on the threat model in the afternoon

*Today:*

- Pausing on the logging review/investigation for a day or two to address the main view may never launch issue

*Blockers or Asks:*

- None

# John

*Yesterday:*

- Helped with 4.14 UEFI/legacy problem
- Worked on sd-export-usb auto attach

*Today:*

- sd-export-usb auto attach

*Blockers or Asks:*
- Could use help with udev rules <- Conor may be able to help

# Kev

*Yesterday:*
Kernel testing, support tasks, filed a docs PR: https://github.com/freedomofpress/securedrop/pull/4970 to address keepassx UX issue #4335

*Today:*
GPG code hunting, more support, more kernel testing (looks like problem was UEFI support, will confirm later)

*Blockers or Asks:*
None.

# Kushal
Day off

# Mickael
 
*Yesterday:*
- Debugged kernel isses w/John and Kev, the issue is w/ EFI, sent a new kernel with EFI config fixes to Kev for further testing
- Reviewed (and merged) proxy logging
- Reviewed for the lsblk fix
 
*Today:*
- Another pass https://github.com/freedomofpress/securedrop/pull/4879
    
*Blockers or Asks:*
None

# Nina

*Yesterday:*
- Lots of UX chatter, but wasn't able to focus on export yet
 
*Today:*
- Export
    
*Blockers or Asks:*

# Ro

*Yesterday:*
Time off 

*Today:*
- Support/email catch-up
- DigiSec catch-up
    
*Blockers or Asks:*
None