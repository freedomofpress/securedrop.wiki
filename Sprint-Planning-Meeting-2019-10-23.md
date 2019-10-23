## Sprint Planning Meeting, SecureDrop, October 23, 2019
### Sprint timeframe: Beginning of Day (PDT) 2019-10-23 to Beginning of Day (PDT) 2019-11-06

#### 0) Retrospective

What we said we would do:

SecureDrop Core: Release SecureDrop 1.1.0

Sprint goal fully met: 
- SecureDrop 1.1.0 released on a tight QA timeline (including docs updates), in time for Tails 4 upgrade.

SecureDrop Workstation: Export/USB detection fixes, fix showstopper bugs

Sprint goal partially met:
- Exports now handled on separate thread, small UI fixes landed
- Progress on further debugging lsblk/lsusb behavior, but no firm solution yet
- Landed fix for download showstopper bug
- Instituted regular face-to-face meetings to resolve UX questions & prioritize polish issues

Additional accomplishments:
- Landed UI fix for non-English locales
- Landed qrexec policy changes (community PRs by @pierwill)
- Landed SD client deletion fix (community PR by @deeplow)

Other feedback/comments:
- Big win for documentation. Apt backend, storing build logs. Release process overall is more transparent now. +1
- Very smooth localisation/translation merge, even if it was done on release day. We added 2 languages +1 to this
  - As always, this had much to do with Erin. She got the Slovak reviewer going.
- When we have a release during a sprint it's often all hands on deck, we might want to consider switching to a kanban style for that period. what do y'all think? +1(someone has to explain kanban style)
  - Action: Check in close to 1.2.0 release sprint

#### 1) Review important dates and time commitments

```
2019-10-23 to 2019-10-24: Time off: Kev
2019-10-25              : Time off: Conor, Mickael
2019-10-28              : Time off: Conor
2019-10-28 to 2019-11-01: On-site: John, Ro
2019-10-28 to 2019-10-29: Holiday (Diwali): Kushal
2019-11-04              : Time off: Ro
2019-11-05              : Time off: Ro (0.5 day)
```

After sprint period:

```
Mid-November            : SecureDrop Workstation Pilot meetings w/ news orgs
2019-11-09              : Aaron Swartz Day (remote hackathon)
2019-11-19              : QA for SecureDrop 1.2.0 begins
2019-12-03              : Tails 4.1 / SecureDrop 1.2.0
```

Time check:
https://docs.google.com/spreadsheets/d/1pqMsj5w0fXrinEjxivJvnEFgQq0PD270uiyZ3LaPl5M/edit#gid=0

#### 2) Agree on must-achieve sprint goals

- SecureDrop Core: Test 4.14 kernels on supported hardware and prioritize findings
  - Stretch: Resolve first compatibility issues

- SecureDrop Workstation: Solidify export workflow
  - Resolve USB detection issues
  - Implement near-final language and presentation of export-related dialogs for beta

- SecureDrop Workstation: Resolve blockers for Buster migration and finalize migration plan
  - Provision grsec kernel in Debian Buster VM template

#### 3) Task selection and estimation

https://docs.google.com/spreadsheets/d/1fvAjarLmKre-Sakk000yfN5kdo1bKjmcZ7bATO1IdJI/edit#gid=0

#### 4) Board review