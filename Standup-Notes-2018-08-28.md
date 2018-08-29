Participants (alphabetical): Conor, Erik, Kushal

Async update: Mickael

# QA update for SecureDrop 0.9.0 (Mickael)
 
 We should release rc2 as soon as keyring is updated (I am guessing thursday morning), once the following have been addressed:
 * Tag version fix for updater issue #3579, pr #3748: Needs review
 * Can someone please try to reproduce #3749 (SecureDrop updater does not automatically appear in Tails 3.9~rc1)? https://github.com/freedomofpress/securedrop/issues/3749
 * SecureDrop keyring update #3723
 
 Completed:
 * Flask and Werkzeug updates (#3743) Merged in develop and release branch
 * Tooltip for reply read (#3734) Merged in develop and release branch
 * Localized tooltips (#3736) Merged in develop and release branch
 
 Not needed for release:
 * QA loader: issue 3733, PR 3747: Doesn't really need to be backported, testers can use parameter -n 25 for qa_loader.py. Tested updated test plan to reflect these parameters.

# Conor
 
*Yesterday:* Mostly looking at workstation - plan for packaging salt configs. 
 
*Today:* Non-SD (web/infra)
    
*Blockers:* None
 
# Erik
 
*Yesterday:* Started on pre-release notes for 0.9.0; on-boarding meeting with Nina
 
*Today:* Finish pre-release notes for 0.9.0; create draft contract for Qt dev
    
*Blockers:* None; will share draft for review today and post ~EOD tomorrow

# Kushal
 
*Yesterday:* Pushed Weblate changes, notified Localization Lab. Created PR for version sort issue. Investigated 3642 but cannot reproduce
 
*Today:* Tails issue
 
*Blockers:*
 
# Mickael
 
*Yesterday: SecureDrop QA/Fixes/Review
 
*Today: SecureDrop QA/Fixes/Review
    
*Blockers:* None, but see review priorities above