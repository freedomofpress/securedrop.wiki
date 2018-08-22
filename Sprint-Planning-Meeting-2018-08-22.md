# Sprint Planning Meeting, SecureDrop, August 22, 2018
## Sprint timeframe: Beginning of Day (PDT) 2018-08-22 to Beginning of Day (PDT) 2018-09-05

### 0) Mini retro

Board review:
https://github.com/orgs/freedomofpress/projects/1

What did we get done? What do we want to change?

- Erik: Reasonable progress but under-estimated impact of hiring-related work on Conor, Mike; we also still tend to underestimate functional testing / CI tasks.
- Erik: Still stretching ourselves too much, considering team capacity. Hard to avoid given inter-dependencies but let's be very cognizant of where we can defer/sequence changes.
- Conor: Getting rid of single monolithic vagrant file has implications for coming changes. Maybe do a code review session.

### 1) Review important dates and time commitments

```
2018-08-22:               0.9.0: Feature freeze (by EOD)
2018-08-24:               PTO: Erik
2018-08-24 to 2018-08-29: PTO: Harris
2018-08-27 to 2018-08-31: PTO: Kevin
2018-08-24 to 2018-08-28: PTO: Mike (move)
2018-08-30 to 2018-08-31  PTO: Emmanuel (move)
2018-08-28:               PTO: Jen
2018-08-29:               0.9.0: String freeze
2018-09-05:               0.9.0: Release (by EOD)
2018-10-25:               (Tentative) 0.1alpha release of SecureDrop Workstation
```

Time check: https://docs.google.com/spreadsheets/d/1DY3Vh3M_WN_kcQsj-VLhiFXRvBmwYiI5SEou54Huz6g/edit#gid=0

### 2) Decide on must-accomplish goals. Proposed:

- Prepare for successful release of SecureDrop 0.9.0, leveraging recent functional testing work for QA
- Complete API proxy for SD Workstation

### 3) Review issues on 0.9.0 milestones that may not make it to 0.9.0

https://github.com/freedomofpress/securedrop/milestone/44

- OSSEC update: removed from milestone
- kernel source offer docs: removed from milestone

### 4) QA process:

- Must test on officially supported hardware (NUCs, BRIX, Mac Mini) + select 1U servers (ProLiant, PowerEdge)
- Use QA matrix to capture high level results: https://docs.google.com/spreadsheets/u/1/d/1hp85kSusSO_nsR0oLLGukr44mGufqSbbP5wi_THqW7U/edit#gid=652784916
- Use epic issue for reporting application test results: https://github.com/freedomofpress/securedrop/issues/3727
- Use standup to assign daily QA responsibilities
- Add small-to-medium size issues (~4) that come up during QA immediately to sprint backlog; discuss larger issues during standup

Specific areas to test:

- securedrop-keyring
- API
  - Includes schema migration
- Replies visible to journalists
  - Includes schema migration
- Passlib
  - Includes schema migration
- Kernel testing

### 5) Finalize sprint backlog and estimates:

https://docs.google.com/spreadsheets/d/1dqqZbWDLwpFjD1caNtTJw9rTVgvpsys7U3cmuyqoFoU/edit#gid=0