## Sprint Planning Meeting, SecureDrop, 2021-07-07
### Sprint timeframe: Beginning of Day (PDT) 2021-07-07 to Beginning of Day (PDT) 2021-07-21

#### 1) Q3 roadmap revisions (cont'd)

- Review prioritization framework for features & non-features
- Agree on initial commitments for items marked as "tentative"
- Consider key items we did not discuss:
    - SecureDrop Client i18n
    - SecureDrop Server a11y improvements
    - SecureDrop Server Source Interface research & improvements
    - SecureDrop Workstation pilot conclusion

SecureDrop Workstation User Stories Spreadsheet:
https://docs.google.com/spreadsheets/d/1DQEQp-0e6zN-pCPa0qqY-MGtmpc2SN5mzUsR4nEkpCQ/edit#gid=0

SecureDrop Roadmap:
https://github.com/freedomofpress/securedrop/wiki/Development-Roadmap

#### 2) Review key dates and time commitments

```
Through July             : Conor very reduced availability
Soonish??                : Qubes OS 4.1 RC1
2021-07-08               : SecureDrop 2.0.1 
                           (admin dependency updates; tag signed w/ new key)
2021-07-12 to 2021-07-16 : Time off: Kevin
2021-07-13               : Tails 4.20 release
```

After sprint period:

```
2021-07-21 to 2021-07-22, 2021-07-26 : Time off: Allie
2021-07-23               : FPF holiday
2021-07-28 to 2021-07-29 : SecureDrop Summit
2021-07-29 to 2021-08-03 : Time off: Cory
Early August             : Time off: Kev
```

Learning time notes:
- (Erik) Poked a bit at E2E repo, more to come
- (Kev) Poked at E2E repo
- (Kushal) Revisiting Rust / new books
- (Cory) Getting acquainted with Rust

#### 3) Agree upon top 3 priorities

Proposed:

- Ship SecureDrop 2.0.1 (RM: Kev, Comms: Ro, no LM needed)
- Unbreak reproducible builds on SecureDrop Workstation
- Land & begin testing Safe Deletion and other pending changes for SecureDrop Client (w/ updated SDK), SecureDrop Export

#### 4) Select and estimate asks

https://github.com/orgs/freedomofpress/projects/1

Estimation notes:

- https://github.com/freedomofpress/securedrop/pull/5988 - 4 / Kushal / Kev
- https://github.com/freedomofpress/qubes-template-securedrop-workstation/issues/20 - 4
- https://github.com/freedomofpress/securedrop-client/issues/1264 - 4 if only component setup
- https://github.com/freedomofpress/securedrop-client/issues/1265 - 8
- https://github.com/freedomofpress/securedrop-client/issues/1252 - 4

