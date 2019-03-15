Participants (alphabetical): Allie, Conor, Emmanuel, Erik, Heartsucker, Jen, John, Kevin, Kushal, Mike, Mickael, Nina

# Topics and Call-outs

- [Erik] Update to board: Will make a habit of introducing "Nominated for next sprint" column ~mid-sprint, then always remove it after sprint planning. Unless you're Jen or Erik, please get a +1 before moving stuff there so it doesn't end up duplicating the larger backlog.

- [Erik] Motion to close https://github.com/freedomofpress/securedrop/issues/4202 - apparently harmless one-time (on upgrade) gnupg error we've not been able to reproduce - agreed to close

- [Erik] Motion to keep open but remove from backlog https://github.com/freedomofpress/securedrop/issues/4206 - tor packages not upgraded immediately, won't make this point release, and won't help us unless we decide to cut another one - agreed

- [Kev] Release update: Changes for RC1 are in place. Have created QA matrix, simplified scenarios from 0.12.0 (removing fresh install on 1U hardware). Will draft test plan after this meeting.

- Recap of branching and PR strategy: PRs go first into `develop`, then backported into release branch.

- PSA: Don't forget that SecureDrop maintainers can write to contributor forks by default. 

- PSA: String and feature freeze is now the same date, i.e. string freeze is two weeks out, not one week out. 

- PSA: Minor nomenclature note - Flaky tests != flake8 lint failures. 


# Allie

*Yesterday:* At onsite all day

*Today:*
- Hardware install today with Conor
- Ready for final review: https://github.com/freedomofpress/securedrop-client/pull/254
- Review https://github.com/freedomofpress/securedrop-client/pull/271
- Work on test: https://github.com/freedomofpress/securedrop-client/pull/270

*Blockers:*
- None

# Conor

*Yesterday:*
Reviewed 4252, 4231, and 4257

*Today:*
Non-SD work, returning to SD work tomorrow

*Blockers:*
None

# Erik

*Yesterday:* 

- Support tasks, non-SD org work
- Light NoScript follow-up, NoScript RC is up that should narrowly disable the buggy functionality on Tor

*Today:*

- More support, non-SD org, docs & issues work
- Test NoScript RC
    
*Blockers:*
None

# Heartsucker
[Out for the night]

# Jen

*Yesterday:*

- Was at news org onsite all day doing Xenial upgrade

*Today:*

- Meeting heavy day
- Helping Allie with hardware install
- Otherwise staying in client land
- Doing any rc

*Blockers:*

- None

# John

*Yesterday:*
Finishing up comments and requests for changes in locale, tmux PRs

*Today:*
- More on the above
- Meetings fun
- Infra PR I need to finish up

*Blockers:*
May need help w/ infra PR

# Kev

*Yesterday:*
- Support catch-up

*Today:*
- Worked through setting up FPF workstation via infra repo instructions
- QA matrix, test plan work
- Cont'd support tasks

*Blockers:*
- Need Conor's attention on infra PR

# Kushal
 
*Today:*
 - Rereviewed https://github.com/freedomofpress/securedrop/pull/4233 and merged
 - Was stuck with https://github.com/freedomofpress/securedrop/pull/4252 while reviewing
 - Meeting with Localization Labs team
 - Updated forum post and weblate message for the 0.13.0 release+string freeze dates
 - Conveyed the same to the Localization Labs team members
 - Will build up the personal contact list of all the translators during Locallization Labs summit before IFF.
*Tomorrow:*
 - Hopefully QA on the RC1 debs
*Blockers:*
- None

# Mickael
 
*Yesterday:*
- Reviewed tmux, locale PR
 
*Today:*
- Will modify cherry-pick PR to merge into 0.12.1
    
*Blockers:*
None

# Mike
 
*Yesterday:* No SD work for me
 
*Today:* I noticed Kushal indicated problems with weblate - I see a pending update. we should try implementing that soon.
    
*Blockers:* None
 
# Nina

*Today:*
- Capturing notes from meeting, will publish on GitHub VisDe updates
    
*Blockers:*
None

