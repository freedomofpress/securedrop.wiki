Participants (alphabetical): Conor, Emmanuel, Erik, Heartsucker, Jaysinh, Jen, Josh, Kevin, Kushal, Mike, Mickael, Nina

# Call-outs

- Release update: No RC3 issues, but found issue in docs about i18n instructions re: string feeze -- docs issues incoming.

# Conor
 
*Yesterday:* Merged GCE CI PR. Otherwise, no forward progress in SD land, other than Xenial-related planning discussions.
 
*Today:* Working on the iptables _apt user allow. Was hoping for a short path like appending to rc.local, but due to the POLICY/JUMP logic in iptables, looks like we'll have to edit the iptables rules on-disk. Must be careful to accommodate for older versions of the file, to make sure sed matches. =/ Consider adding to support blast for info grab: how old are certain files such as the iptables rules (indicates when Ansible logic last changed the file).
    
*Blockers:* None.
 
# Emmanuel
 
*Yesterday:* 

Non-SD, support client check-ins 

*Today:*

Client follow-up & support data management
    
*Blockers:*

None
 
# Erik
 
*Yesterday:*

- Xenial planning with Jen/Conor, added a lot of issues to epic https://github.com/freedomofpress/securedrop/issues/3204 - still needs more sequencing/organizing work
- completed pre-release messaging for 0.11.0;
- hiring & support work;
- a UX research session with Nina in the afternoon.

*Today:*

- more hiring/support work
- more spec work for workstation
    
*Blockers:*

None

# Heartsucker

Work related to migrations on the client
Was looking at pulsar library for handling actors

# Jaysinh:

*Yesterday:*

- Worked on fix for clearing conversation view when source is deleted https://github.com/freedomofpress/securedrop-client/issues/195

*Today:*

- Contining previous development of fix for clearing conversation view when source is deleted https://github.com/freedomofpress/securedrop-client/issues/195

*Blockers:*

None

# Jen
 
*Yesterday:*
 
- Hiring
- MVC discussions w/ Josh, documented outcome in issue
- Bit of PR review in client repo

*Today:*

- Audit follow-up
- May help with localization issues

*Blockers:*

None

# Josh

- Per ^^, MVC discussions
- Spent some time on unstarring issues -- looks like an issue in SD itself behaving oddly

*Blockers:*

Kind of blocked on unstarring issue, but will investigate further

# Kevin

*Yesterday:*

Finished up RC3 testing for upgrade scenario for NUCs

*Today:*

Support issue & more support tasks; going back to RC3 testing

*Blockers:*

None
 
# Kushal
 
*Yesterday:*
 - Updated the issue with 0.11.0-rc3 QA result
 - Updated weblate for string freeze, and annouced in the forum.
 - Discussion the localization lab about clarification of development life cycle (feature freeze, string freeze).

*Today:*
 
*Blockers:* None
 
# Mike
 
*Yesterday:* Uber distracted with various infra tasks
 
*Today:* Pressing forward on GCE nested cleanup
    
*Blockers:* None
 
# Mickael
 
*Yesterday:*

Focusing on RC upgrade testing QA, finished, some backup testing pending
 
*Today:*

Will prep physical instance
    
*Blockers:*

None

# Nina

*Yesterday:*

Power outage, user test in the PM
 
*Today:*

Picking up visual design tasks
    
*Blockers:*

None