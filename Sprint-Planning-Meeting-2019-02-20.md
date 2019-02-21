##### Sprint Planning Meeting, SecureDrop, February 20, 2019
#### Sprint timeframe: Beginning of Day (PST) 2019-02-20 to Beginning of Day (PST) 2019-03-06

### 0) Board review

https://github.com/orgs/freedomofpress/projects/1

QA feedback: Heavy coordination for 1U servers, adding a lot of lag
Kev: Let's figure out remote access to those again
Felt that from the testing perspective that we have larger scope for this release than maybe needed. Need to keep releases at a testable size

Jen: Consequence of our taking more time for Xenial -- aim for point release soon

1) Review important dates and time commitments

```
2019-02-26              : SecureDrop 0.12.0 Release Day
2019-02-28 to 2019-03-03: Kushal at NULLCON (SecureDrop & Tor workshop)
2019-03-04 to 2019-03-05: Kevin at on-site
2019-03-05              : Conor and Jen at on-site
```
After sprint period:

```
2019-03-19              : Tails 3.13 / SecureDrop 0.12.1 (combined Trusty/Xenial release)
```

Time check: https://docs.google.com/spreadsheets/d/1BFyWa-VC_OsAWpAqL9bsIWu-SRtlb-iF-069JIjmfmg/edit#gid=0

### 2) Agree on must-achieve sprint goals

- Test and release SecureDrop 0.12.0 with Xenial support
- Through hands-on & remote support, enable the first set of successful upgrades to Xenial

### 3) Task selection and estimation

https://docs.google.com/spreadsheets/d/1vBu67F6cyN7xwzOuYHv6s-GacwasYNytDLgNL1MPke0/edit#gid=0

### 4) Mini stand-up

Participants (alphabetical): Allie, Conor, Emmanuel, Erik, Heartsucker, Jen, John, Kevin, Kushal, Mike, Mickael, Nina

#### Allie

*Today:*
- Rename files PR
- Deeplow's PR

*Blockers:*
None

#### Conor

*Today:*
- Yesterday, began Xenial clean install on 1U hardware
- Pass creds to test for remote testing to Kev
- Facilitate backup/restore conversation by rereading review of 4133

*Blockers:*
None

#### Erik

*Today:*
- Sprint planning follow-up
- Docs
- Issues related to the client

*Blockers:*
None

#### Heartsucker
- Help with release as needed

#### Jen

*Today:*
- Getting rid of Weblate alert that's still showing up
- Finish up 4155

#### John

*Today:*
- Maybe hardware, GPG setup

*Blockers:*
May need help for GPG setup

#### Kev

*Today:*
- Backup/install/restore testing and investigation related to that

*Blockers:*
None

#### Mickael
 
*Today:*
- Went through upgrade testing, filed bug, AppArmor rules not being updated
- Ubuntu version of Tor was installed during one run, investigating
    
*Blockers:*

#### Mike
 
*Today:* web development tooling on our tracker repository, logging story on django :fingers_crossed:
 
*Blockers:* Nope