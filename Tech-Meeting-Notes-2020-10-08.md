# SecureDrop Tech Meeting
## 2020-10-08

### Topic: Preserve UUID records of deleted users

Background: https://github.com/freedomofpress/securedrop/issues/5467

Proposal on the table is:
- preserve UUID of deleted users and blank their records
- add `deleted` column to users
- add placeholder `deleted`  user for legacy deleted users

CONSENSUS: Threat modeling session for this proposal, then potentially line up for 1.7.0

### Topic: unhandled FileNotFoundError when files have been manually deleted from disk

CONSENSUS: Most likely, initial implementation will only show an error; exact wording/contents TBD, will get Nina's input as well

Background: https://github.com/freedomofpress/securedrop/issues/4787

### Topic: Marking grsec kernel as default in Focal

Epic was updated per discussion
https://github.com/freedomofpress/securedrop/issues/4768

### Topic: Running apt-get upgrade in container during build process

Background:
https://github.com/freedomofpress/securedrop/issues/4533

One additional suggestion added to issue.

