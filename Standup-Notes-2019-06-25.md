Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael

# Topics and Call-outs

- 0.14.0 release responsibilities:
    LM: John
    Deputy LM: Kushal
    RM: Jen
    Deputy RM: Allie
- Feature freeze & string freeze for 0.14.0 EOD (pacific time) today
- Canceling support sync today, but will likely happen next week to discuss pending on-sites

# Allie

PTO

# Conor

*Yesterday:*
- Review of tiny SDK CI PR
- Group discussion of John's py3 dev env PR

*Today:*
 - Working on SDW kernel updates with Mickael (testing CD flow)
 - Small service config improvements for Redmine, Onions

*Blockers or Asks:*
- Mickael: PR to dev-packages-lfs repo, let's monitor for CD success

# Erik

*Yesterday:*
- Add'l survey outreach
- SD Support (planning two on-sites)
- PR to replace upload icon
- Final bits of review on Kev's docs PR
- Started on screenshot updates in journalist guide

*Today:*
- Finish screenshot updates in journalist guide
- Sprint planning prep for tomorrow

*Blockers or Asks:*
- Review of upload icon PR before feature freeze would be appreciated

# Jen

*Yesterday:*

- Did review of Allie's reply download API job https://github.com/freedomofpress/securedrop-client/pull/413
- Worked w/ Allie regarding her staging env which is now all sorted, and then debugged what we should be doing regarding this bug https://github.com/freedomofpress/securedrop-client/issues/432
- Testing of John's python 3 PR, lookin pretty good standing by to pick up again today when ready

*Today:*

- Release ticket/test plan
- Small CI change followup to the other CI changes in the repos to make requirements such that builds fail when the build requirements are not updated.
- CI change to build securedrop-proxy nightly (small PR, since securedrop-client nightly builds were merged)
- API retry job still needs some changes - needs securedrop-sdk updating on our pip mirror, which hopefully I'll get to trying as I want to see if my creds still work

*Blockers or Asks:*

- None

# John

*Yesterday:*

- https://github.com/freedomofpress/securedrop/pull/4544 (Python 3 in dev env)
- https://github.com/freedomofpress/securedrop-client/issues/163 (extract filenames)

*Today:*

- https://github.com/freedomofpress/securedrop/pull/4544
- https://github.com/freedomofpress/securedrop-client/issues/163

*Blockers or Asks:*

- None

# Kev

*Yesterday:*
- Functional pytest PR (rebase/rewrite)
- Admin Workstation rebuild docs tweaks

*Today:*
- Support-related tasks
- Back to functional pytest PR
- Upload icon change

*Blockers or Asks:*
- None

# Kushal
 
*Today:*
- Reviewed and merged https://github.com/freedomofpress/securedrop-proxy/pull/37
- Reviewed and approved https://github.com/freedomofpress/securedrop-client/pull/421 (I still want one more person to have a look before merging)
- Reviewed and merged https://github.com/freedomofpress/securedrop-client/pull/434
- Created https://github.com/freedomofpress/securedrop-client/issues/435 it was a duplicate
 
*Tomorrow:*
 - Merge relase branch to i18n in weblate for translation
 - Do the forum post and also inform the community
 - https://github.com/freedomofpress/securedrop-debian-packaging/pull/56
 
*Blockers or Asks:*
- None 

# Mickael
 
*Yesterday:*
- Fixed SDW kernels -- issue was w/ kernel version, metapackage modifications. Changes are in the LFS repo, need to be QA'd and pushed to apt repo
 
*Today:*
- Discovered that some of the MDS mitigations are not fully applied in the SecureDrop kernels. Working on a branch to enable them (changing grub command line options). May need urgent review/merge.
- Cont'd work on printing
    
*Blockers or Asks:*