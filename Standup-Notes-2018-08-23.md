Participants (alphabetical): Conor, Emmanuel, Erik, Harris, Jen, Kevin, Kushal, Mike, Mickael

# QA update for 0.9.0 (Mickael)

Branched 0.9.0 RC1 this morning. Don't have 0.9.0 debs up, once CI failure is sorted out, will put debs on apt-test. 

QA plan: https://github.com/freedomofpress/securedrop/issues/3727

Today:
- rack-mounted servers
- Mac Minis

Add test for source interface to test plan

# Conor
 
*Yesterday:* Spent time in Qubes world - reviewing Mickael's word.
 
*Today:* More ^^, meetings, hiring
    
*Blockers:* None
 
# Emmanuel
 
*Yesterday:* SD Support, non-SD work
 
*Today:* Almost only non-SD work, some Support work if time permits. Will mail NUCs
    
*Blockers:* None
 
# Erik

Reminder: Erik on PTO tomorrow
 
*Yesterday:* Follow-up with auditors. With Jen, started building out user stories for graphical client: https://docs.google.com/spreadsheets/d/1DQEQp-0e6zN-pCPa0qqY-MGtmpc2SN5mzUsR4nEkpCQ/edit#gid=0

*Today:* Discussion re: operating model for web development (SD.org development contract signed). More timeline planning for 0.1alpha. Hiring & non-SD work.
    
*Blockers:* None
 
# Jen
 
*Yesterday:* SD flow chart. Assisted Mickael with test plan. Reviewed reply endpoints from Kushal's. Finished write-up regarding HTTPSEverywhere SecureDrop ruleset. Took a pass at the functional testing branch - posted update in ticket. 
 
*Today:* Help where needed for release work, will review PR #3 on proxy repo. Will look at bug fixes for 0.9.0
    
*Blockers:* None

# Kevin

*Yesterday:* Tested multi-server dev env using latest version of Vagrant. Looks fine but no need to change for this release. Support tasks

*Today:* More ^^, testing 0.9.0 - Mac Mini

*Blockers:* None
 
# Kushal
 
*Yesterday:* Late night started reading on Debian packaging for Python packages.
 
*Today:* Filed https://github.com/freedomofpress/securedrop-proxy/issues/4 , created a PR for issue #11 on sdclientapi to remove mypy_extensions. Because Debian Stretch is old. I will help to create proper setup.py for workstation/client related python projects for Debian packaging.
 
*Blockers:* None
 
# Mike
 
*Yesterday:* SecureDrop forum migration. 
 
*Today:* Don't plan on finishing that today but hoping to iron out more solid plan. 
    
*Blockers:* None
 
# Mickael
 
*Yesterday:* Thanks for review. Built new workstation template. Final piece is to serve reliably the template RPMs.
 
*Today:*
    
*Blockers:*

# Extended discussion

Storing files encrypted in sd-svs APP VM: https://github.com/freedomofpress/securedrop-workstation/issues/90

- Investigate user experience for passphrases
- Update threat model and score passphrase use - Mickael will update