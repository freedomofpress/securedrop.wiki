Participants (alphabetical): Conor, Emmanuel, Erik, Jaysinh, Jen, Kevin, Kushal, Mike, Mickael, Nina

# Call-outs

Release:
- Did QA for 0.11.0, found that grsec package was not updated; Mickael confirmed and created PR fix. After that is reviewed, need to cut another RC.

# Conor
 
*Yesterday:* Added docs to GCE CI PR (https://github.com/freedomofpress/securedrop/pull/3909). Tiny reorgs, broke CI briefly, updated it again this morning.
 
*Today:* Shepherding 3909 across the finish line. Looking good. Mike noted that Jenkins job isn't currently running, so ignoring for that for now (won't break SD CI). 
    
*Blockers:* None
 
# Emmanuel
 
*Yesterday:* (Friday) Learning/support
 
*Today:* Client contracts and other support follow-up
    
*Blockers:* None
 
# heartsucker

*Blockers*

Found a bug that makes it impossible to send replies because the repaints of the UI blow away the QTextEdit box and replace it with a new one.
https://github.com/freedomofpress/securedrop-client/issues/185

# Erik
 
*Yesterday:*

(Friday)

- Got Qubes (incl. workstation code) back into fully working order
- Various hiring-related follow-up
- Work on support contract

*Today:*

- Pre-release announcement
- More support-related follow-up
- More hiring (phone screen, candidate follow-up)
- Xenial planning
    
*Blockers:*

None

# Jaysinh:

*Yesterday:*

(Friday, Saturday)

- Didn't got much time. Walkthrough the bugs raised by Eric.

*Today:*

- Fix for preventing client crash when Journalist is trying to delete an source in offline mode. (https://github.com/freedomofpress/securedrop-client/pull/205)
- Working on https://github.com/freedomofpress/securedrop-client/issues/195

*Blockers:*
None

# Jen
 
*Yesterday:* (Friday/this morning)

- Reviewed/merged jaysinh's delete bugfix PR, heartsuckers gpg PR, some other small PRs in client land
- Fixed minor bugfix resolving client app crash due to gpg homedir
- Learning time
- Tested the intel-microcode removal, all good to go

*Today:*

- Standing by to review anything for 0.11 release process
- Looking into qt MVC framework stuff in prep for client arch discussion tomorrow
    
*Blockers:*

None

# Josh

After sprint planning, was busy w/ other projects. Concentrating on SD this week. Will start on sprint tasks -- e.g., unstarring bug. Will be in SF office.

# Kevin

*Yesterday:*

(Friday/this morning) - Get network driver working on new NUCs, not much luck yet. Testing Xenial now, which is working!

*Today:*

- Support tasks
- Updates to QA test plan, running through upgrade path for 5th gen NUCs

*Blockers:*

None
 
# Kushal
 
*Yesterday:*

- Did release QA for 0.11.0-rc2
- Found the issue of the securedrop-grsec package not getting updated, mickael filed #3955
- Now testing #3955 
 
*Today:*

After string freeze, will enable Greek

*Blockers:*
 None

# Mike
 
*Yesterday:* Preliminary scoping of automatic clean-up of dangling Nested Virt CI instances
 
*Today:* Start implementation of nested virt ci cleanup
    
*Blockers:* No Tim Hortons near me
 
# Mickael
 
*Yesterday:* Opened PR for microcode package. Once Kushal has tested GPG key, Kushal, you could push version bump to branch that I've opened.
 
*Today:*
    
*Blockers:* None

# Nina

*Yesterday:* (Friday) Debugging prototypes, finding new bugs :)
 
*Today:* Working on visual design for client.
    
*Blockers:* None