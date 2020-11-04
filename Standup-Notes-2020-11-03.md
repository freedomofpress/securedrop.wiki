Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael, Ro
 
# Topics and Call-outs

## SecureDrop Workstation 0.5.0 Release
- Release ticket: https://github.com/freedomofpress/securedrop-workstation/issues/624
- QA matrix: https://docs.google.com/spreadsheets/d/1yrppdSQ8mQS6kW9ZnZI_h9A2_haMjzAPKOSYhgAby6M/edit#gid=1369125213

- Logging issue: 
    - (Kev) In order for all AppVMs to log to sd-log, a config file needs to be put in place that configures the target VM. This was previously added to the individual templates, that's no longer the case. This is a change to the Salt config, so we probably need to push a new RC to yum-test. One side effect to watch out for is ot make sure that logging is still disabled in sd-gpg.
    - (Conor) Happy to help with RC

- Markdown (.md) files

    - (Kushal) I'm seeing gedit immediately exit when opening markdown file opens

    - (Conor) Will try to reproduce


- Printer testing

    - Ran into an old issue with PPD file that I thought was fixed, reopening: https://github.com/freedomofpress/securedrop-export/issues/51


- Pre-release comms

## Discussion re: handling files that are missing on the filesystem in Journalist Interface & SecureDrop Client

- https://github.com/freedomofpress/securedrop/pull/5573 seems like an immediate improvement of this case


# Allie
 
*Yesterday:*
- Printer testing for template consolidation QA: it works but
- Got to 100% test coverage for storage.py with the new Seen code

    - While writing tests, found some issues on the seen branch and fixed them

- Met with Mickael to troubleshoot and fix expired test source key (Thanks Mickael!!)

*Today:*
- Test logging once fix is out
- Review FileNotFound PR for JI
- Review Mickael's PR to add mac requirements update
- Continue to write unit tests

*Blockers or Asks:*
- Seen tables PR ready for review

    - Mickael will aim to review, likely tomorrow.

 
# Conor
 
*Yesterday:*
- SDW 0.5.0 QA, sad path testing, filed report
 
*Today:*
- Review of incoming logging fix for 0.5.0-rc3
- Building/publishing 0.5.0-rc3
- SDW 0.5.0 QA, fresh install testing
- Evaluating markdown file behavior (noted by Kushal)
 
*Blockers or Asks:*
- Kev: Holler for review of logging change, I'll help with packaging too
 
# Erik
 
*Yesterday:*
- QA

*Today:*
- QA or other pre-releaes help
- UXfund proposal
- Non-SD work
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*

- cryptography upgrade review
 
*Today:*

- filing issue(s) prompted by cryptography upgrade review
- other reviews
- a couple of non-SD meetings

*Blockers or Asks:*

- none

# Kev
 
*Yesterday:*
- Put in PR for 5606 (functional tests)
- Support comms
- Fresh install

*Today:*
- Uncovered logging bug, will be working on fix & RC3

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
- QA
 
*Tomorrow:*
- Review / sprint tasks
- Log improvements: Investigating ways to ensure that VM name cannot be "impersonated" by log-submitting VM

*Blockers or Asks:*
None

# Mickael
 
*Yesterday:*
- sdk
*Today:*
- digisec review
- updating mac requirements
- reviewed PRs for updated changelogs, but will hold off until we have fix for RC3

*Blockers or Asks:*
None

# Ro
 
*Yesterday:*
- Mostly support comms + meetings
- Oslomet
- DST standup and a couple DST tasks

*Today:*
- Support comms
- Hardware procurement
- tasks from yesterday: reinstall/NUC8 docs review/v3 restore docs
- Icinga directory listing update

*Blockers or Asks:*
- none today; when the dust settles I'll request 5 min with someone from Infra to make sure my PRs to infra repo are as desired, in anticipation of some Icinga cleanup PRs I'll submit next week