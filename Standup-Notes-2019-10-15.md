Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kushal, Mickael, Ro

# Topics and Call-outs

Release update:
- RC2 is out, some folks have already done QA. Kushal reported issue w/ apt upgrade in VMs -- keep an eye on journalists not being able to reply to sources (#4909)
- John has been testing on NUCs, more testing greatly appreciated

Translation Tuesday update:
- String changes in Norwegian (translation updates), merging those later this week

Other topics:
- Delete-on-merge
  - Enable everywhere except SD core
  - Maintainers: please delete branches on merge in SD core

- Tails HW testing
- Support sync later today: yes, one topic


# Allie

*Yesterday:*
- Export testing, left note in architecture spike issue for follow-up: https://github.com/freedomofpress/securedrop-export/issues/15#issuecomment-541268254
- More VM startup issues, even w/ Marek's fix in place

*Today:*
- Start on download timeout issue
- Available for PR review

*Blockers or Asks:*
None

# Conor

*Yesterday:*
- Minor backport approvals
- Otherwise non-SD web/infra work

*Today:*
- John is officially maintainer, will flip bits and ping Jen for approval
- Beginning docs for backend apt release procedures
- Otherwise, again non-SD web/infra work (related to donations integration)

*Blockers or Asks:*
- Jen stand by to approve John's elevated privileges

# Erik

*Yesterday:*

(Friday)
- Hiring
- Redmine testing

*Today:*
- Pre-release comms
- Workstation pilot plan

*Blockers or Asks:*
None other than pre-release comms review

# Jen

*Yesterday:*

I was on PTO on friday

*Today:*

- export refactor (not truly a pure refactor because it moves processing into its own thread) PR almost ready, made test updates this morning, my plan today is to test in Qubes and then will mark as ready for review: https://github.com/freedomofpress/securedrop-client/pull/563/files
- CI failing in client repo due to unrelated issue (re-ran master CI to check) which I'll debug after meetings
- Any 1.1.0 release bits as needed, can pivot to QA tomorrow if needed, will defer to RMs ;)
- review run through client PRs e.g. https://github.com/freedomofpress/securedrop-client/pull/564

*Blockers or Asks:*

- Conors update has the github updates for john so will review

# John

*Yesterday:*

- QA fails (v3 SSH stopped working, while v2 was OK. Ate a bunch of time, could not repro today)

*Today:*

- Getting QA out of the way

*Blockers or Asks:*

# Kev

On-site

# Kushal
 
Comp day

# Mickael
 
*Yesterday:*
(PTO Friday)
 
*Today:*

- Release tasks and QA
- Maybe pick up https://github.com/freedomofpress/securedrop-client/pull/564
    
*Blockers or Asks:*
None

# Nina

(No update. Half-day, will be poking at print later)
 
# Ro

*Yesterday:*
(Friday)
- Catching up on quotes for SD/digisec
 
*Today:*
- Support issue follow-up
    
*Blockers or Asks:*
- None, FYI currently do not have Confluence access