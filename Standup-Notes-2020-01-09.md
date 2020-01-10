Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal (async), Mickael, Nina, Olivia, Ro

# Topics and Call-outs
- Mickael to demo wip updater/launcher
- Brief FPF strat plan update

# Allie
 
*Yesterday:*
- Test export & print flow, dialogs
 
*Today:*
- Conversation updates PR
- Scroll to bottom PR : https://github.com/freedomofpress/securedrop-client/pull/685
- Next task from the sprint

*Blockers or Asks:*
None

# Conor
 
*Yesterday:*
- Began work on S3 -> lfs port (https://github.com/freedomofpress/securedrop-debian-packaging/issues/109 ) - would like to use same repo if possible, may complicate functioal tests

*Today:*
- Cont'd on ^^
 
*Blockers or Asks:*
None
 
# Erik
 
*Yesterday:*
- Sprint planning and associated follow-up
  - Note: new issues added we must resolve prior to release:
       RPM signing story: https://github.com/freedomofpress/securedrop-security/issues/18
       Werkzeug dependency update: https://github.com/freedomofpress/securedrop-proxy/issues/43
- SD support follow-up & strategic plan work

*Today:*
- Hiring
- SD support follow-up
- Test Mickael's updater PR
- Start on rename PR
 
*Blockers or Asks:*
None

# Jen
 
*Yesterday:*
- reviewed/tested securedrop-proxy changes from kushal, all lgtm, over to you john
- made the rest of the license PRs for the debian package cleanup changes from mickael, otherwise thats good to go i think (there's one other note about the copyright notices from python dependencies but we can do in a followup)
- started on these rpm nightlies in a branch on my fork

*Today:*
- p meeting heavy day
- otherwise continuing this rpm nightly story
- maybe do a few reviews (i can review the popup dismissal PR(s) from mickael if no one else is available since i do have a printer)
- otherwise peek @ a few wip PRs here and there (kushal syslog, nick's convo view)

*Blockers or Asks:*
- at some point today or tomorrow conor ill probably find some time to chat with you re: rpm builds/deployment
 
# John
 
*Yesterday:*
- Reviews

*Today:*
- Look at securedrop-log PR
- timeout metrics: https://github.com/freedomofpress/securedrop-client/issues/648
- review proxy refactor: https://github.com/freedomofpress/securedrop-proxy/pull/55
- maybe start propagating dh-virtualenv changes: https://github.com/freedomofpress/securedrop-debian-packaging/pull/112
 
*Blockers or Asks:*
- None
 
# Kev
 
*Yesterday:*

 
*Today:*
- SD support
- Reboot/timeout (Ansible) PR 
- Other sprint tasks

*Blockers or Asks:*
Experience/pointers with OpenQA or running Qubes in another host environment would help me think through testing strategy

# Kushal

*Today:*
 
* https://github.com/freedomofpress/securedrop-client/pull/686 reviewed and merged
* Draft PR for new rsyslog based sd-log https://github.com/freedomofpress/securedrop-log/pull/8 
 
*Tomorrow:*
 
*Blockers or Asks:*
 - None

# Mickael
 
*Yesterday:*
- opened PRs for printer popup removal:

        - https://github.com/freedomofpress/securedrop-debian-packaging/pull/122

      - https://github.com/freedomofpress/securedrop-export/pull/46
      
 - work on https://github.com/freedomofpress/securedrop-workstation/pull/396 (updater/launcherUI)
 - non sd work + meetings
*Today:*
    - review https://github.com/freedomofpress/securedrop-workstation/pull/324 (autoattach pr)
    - more work (tests, ui) on updater/laucnh UI
    - revise the copyright pr (https://github.com/freedomofpress/securedrop-debian-packaging/pull/121) /open follow up as applicable
    
*Blockers or Asks:*
None

# Nicholas
 
*Today:* Took a quick look at #593/#473 and ended up deep-diving into the codebase to address #473. The result is this PoC PR: https://github.com/freedomofpress/securedrop-client/pull/688 (which requires some clean-ups, feedback, unit test updates and eyeball mk.1 testing).
    
*Blockers or Asks:* Please check out the PR and I'd love feedback. My next FPF day is Monday and I intend to pick up comments, address concerns and turn it into a "proper" PR after the weekend so folks have time to take a look at what I've put together. 
 
# Nina
 
*Yesterday:*
- Submitted update re: logout screen for source UI ("New identity" case)

*Today:*
- UX mtg 
- Touch base re: sources without keypairs case in client
    
*Blockers or Asks:*
None

# Olivia
- Listening in, coordinating a remote SD training

# Ro
 
*Yesterday:*
 - mostly meetings and support correspondence
 
*Today:*
 - am meetings (DST and prospective SD; details on Wire)
 - meetings + throw my macbook in the lake   
*Blockers or Asks:*
- free macbook for FPF staff (I'm just joking, but I may need support from Kev in person when available)
        