Participants (alphabetical):  Conor, Erik, John, Kevin, Mickael, Nina, Ro (async)

# Top priorities

1) Complete first iteration of Safe Deletion for SecureDrop Client 

2) Complete deliverables for SecureDrop 1.8.2, test them, and issue a point release

3) Update TemplateVMs to Fedora 33

# Topics and Call-outs

## 1.8.2 / release keyring update
- Realized on Friday that there can only be 1 key per UID on keys.openpgp.org; we'll need to re-gen release key with new UID (e.g. year in email address).
- Plan of record is to issue 1.8.2 release on Thursday - Kev/Mickael to manage release
- RC1 will be likely ready for QA by EOD EDT

# Conor
 
*Yesterday:*
- Key rotation testing, encountered some uid-related problems
- Reviewed and merged some SDW fixes 
- Initial review of F33 template migration
 
*Today:*
- Keys, uids, oh my
 
*Blockers or Asks:*
- Erik, please test F33 changes in https://github.com/freedomofpress/securedrop-workstation/pull/695 , still WIP
 
# Erik
 
*Yesterday:*
(Friday)
PTO
 
*Today:*
- Hiring follow-up: scheduling for Internews panels; SecEng & Ops Assistant prep
- Backlog review and associated follow-up
- Further work on template migration for SecureDrop Workstation as time allows
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*
(Friday)
- Started poking at entropy check removal
 
*Today:*
- ^^
- Functional test for safe deletion, if time permits
 
*Blockers or Asks:*
None
 
# Kev
 
*Yesterday:*
(Friday)
- OSSEC PR, keyring fun
*Today:*
- 1.8.2 test plan, debs
 
*Blockers or Asks:*
None
 
# Mickael
 
*Yesterday:*
- PTO
*Today:*
- investigate sprint security issue, no risk of breakage in the near future
- reviewed https://github.com/freedomofpress/securedrop-proxy/pull/88
- review/merged https://github.com/freedomofpress/securedrop/pull/5925#pullrequestreview-655756384
- review/merged https://github.com/freedomofpress/securedrop/pull/5932#pullrequestreview-655761976

-https://github.com/freedomofpress/securedrop-client/pull/1256
- help with 1.8.2 as needed
*Blockers or Asks:*
- None

# Nina
 
*Last Week:*
- Completed UXPin prototype flows & related docs for Safe Delete in Client.
- Contracts signed with Internews for Usable SecureDrop funding.
 
*Today:*
- Vet in AM
- Yes, invoicing. :)
- Qubes stuff, but available for Erik check-in if sought
 
*Blockers or Asks:*
Erik: Check over prototype & design review outline? https://docs.google.com/document/d/19UyNBt4y3hXuc6vsFjXsUCcQOVP6yQQtKY5kbqlrAHM/edit?usp=sharing
Team: Qubes app menu survey closes in one week... pls to get feedback there, if u like! :)  https://survey.qubes-os.org/index.php?r=survey/index&sid=434783&lang=en
 
# Ro
 
- I have a couple instance verification forms/onion names to whip off
- I have some icinga changes to push
- I have a docs task to finish
- otherwise things are semi quiet