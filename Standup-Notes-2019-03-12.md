# Topics and Call-outs

- Critical PRs for release:

1) https://github.com/freedomofpress/securedrop/pull/4231 - tmux disconnect issue - Kevin can do additional testing, Mickal can do final review and merge; (ad-hoc: Conor reviewing)
2) https://github.com/freedomofpress/securedrop/pull/4252 - control locale during Ansible runs - Conor will review ; (ad-hoc: Mickael reviewing)

- Nice to have for release and fairly easy merge:

https://github.com/freedomofpress/securedrop/pull/4233 - graphical updater issue - Conor

Heartsucker is on point to make the release ticket and create the release branch tomorrow (RM for 0.12.1 with kev as deputy RM)

- Localization Lab mentioned that this is very limited time for the translation, in future giving 2 weeks time to the translators will help.

Independent of release:

New docs PR for backup issue: parked in near-term backlog for now, can revisit after feature freeze and progress on key sprint deliverables (will need testing)

# Allie

*Yesterday:*
- Arrived in SF!
- Paired with Jen on debugging the segfault issue when clicking on Source - https://github.com/freedomofpress/securedrop-client/pull/254
- Quick reviewed https://github.com/freedomofpress/securedrop-client/pull/262 - Decryption status
- Opened https://github.com/freedomofpress/securedrop-client/pull/270 - UX parity

*Today:*
- Additional UX work, potentially auth widget
- Continue investigation of segfault https://github.com/freedomofpress/securedrop-client/pull/254

*Blockers:*
None

# Conor

*Yesterday:*
- 1U server work, to support internal Xenial upgrade testing
- Discussed libvirt issues w/ John encountered during review of upgrade box changes

*Today:*
- PR review as noted above
- More 1U work, given misconfigurations yesterday

*Blockers:*
- May need to help John w/ libvirt issues; requesting a brief call from Mickael to confirm/deny host config issues

# Emmanuel
None

# Erik

*Yesterday:* 

- Conversation in progress re: potentional accessibility audit; Jen and Erik will have a call, Erik may be liaison
- Mainly support, organizational work

*Today:*

- More of ^^, in particular, additional Xenial outreach
    
*Blockers:*

None

# Heartsucker

*Today:* Worked on file counter ticket for client, cleanup for alembic work
 
*Tomorrow:* Will be opening ticket for 0.12.1, review client regressions, more client review
    
*Blockers:* 271 in client is ready for review :)

# Jen

*Yesterday:*

- Merged heartsucker's PR: https://github.com/freedomofpress/securedrop-client/pull/255
- Rebased and marked ready for review my PR here: https://github.com/freedomofpress/securedrop-client/pull/262
- Investigated the cause of that seg fault issue a bit, got further but not at the root yet
- Discovered two pretty big bugs in core functionality, which will need additional regression testing

*Today:*

- Make changes to my PR 255, that also contains some important fixes that we should get in ASAP
- Spend a bit more time digging into the seg fault in the client
- Help review UI changes as they come in

*Blockers:*

- None

# John

*Yesterday:*

- Fighting libvirt issues
- Reviews: 4253 and 4233

*Today:*

- Debugging Molecule or libvirt glitch with 4253 and 'make vagrant-package'

*Blockers:*

- Cont'd debugging of libvirt issue

# Kev

*Yesterday:*
- Support backlog
- Put in docs PR for backup issue (see callouts above)

*Today:*
- 1U boxes, test do-release-upgrade

*Blockers:*
Chat with heartsucker regarding deputy RM

# Kushal
 
*Today:*
 - Reviewed https://github.com/freedomofpress/securedrop/pull/4233
 - Reviewed and merged https://github.com/freedomofpress/securedrop/pull/4258
 - Communicated with l10n team
 - WHY DOUBLE admin updater UI? I will file a bug if I can find a proper reproducer.
*Tomorrow:*
 - double admin UI checking (tails)
 - QA train for the release
*Blockers:*
- None

# Mickael
 
*Yesterday:*
- Non-SD work
- Upload latest Tor packages to apt-test (Xenial only); Trusty now missing a not super-critical security fix

*Today:*
- PR review
- John's libvirt issues

*Blockers:*
None

# Mike

(async update)
 
*Yesterday:* None
 
*Today:* None
    
*Blockers:* None
 
# Nina

*Yesterday:*
 
*Today:*
    
*Blockers:*

