### Sprint Planning Meeting, SecureDrop, 2021-01-06
### Sprint timeframe: Beginning of Day (PST) 2021-01-06 to Beginning of Day (PST) 2021-01-20

#### 1) Roadmap review

Current draft roadmap for Q1/Q2 2021:
https://github.com/freedomofpress/securedrop/wiki/Development-Roadmap

#### 2) Review key dates and time commitments

```
2021-01-12: SecureDrop 1.7.0 QA begins
2021-01-18: US Holiday (MLK Day)
```

After sprint period:

```
2021-01-26: SecureDrop 1.7.0 Release
2021-02-23: SecureDrop 1.8.0 Release (last release w/ Xenial support, first release w/ Focal support)
2021-04-30: Ubuntu 16.04 LTS end-of-life
```

####  3) Agree upon top 3 priorities for the next two weeks

- Land key SecureDrop 1.7.0 deliverables (improved v2/v3 warning, OSSEC alerts) and begin QA 
- Complete key Focal deliverables
    - Attempt and document an initial Xenial->Focal migration on hardware
    - Land kernel metapackage changes: Focal-specific kernel package, use of paxctld
    - Land migration to unattended upgrades
    - Stretch goal: early investigation of 5.4 kernel

- Prepare draft PR for "Safe Deletion" in Journalist Interface based on initial user research findings

#### 4) Select and estimate tasks

https://docs.google.com/spreadsheets/d/187HAGyTVrsWydv_Pu-mKSAN8DK016cQsTe_pQN9-110/edit#gid=0