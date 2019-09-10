Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Nina, Ro (async)

# Topics and Call-outs

1.0.0:
- 1 week and 1 day until the release
- L10N update

With a week to go, of our 17 supported languages:

- Four are done: Arabic, Icelandic, Italian, Turkish
- Three just need to address one translation (the result of source string feedback): Catalan, Brazilian Portuguese, Swedish
- One (Dutch) has a single suggested translation pending
- Nine need work: Chinese traditional, French, German, Greek, Hindi, Norwegian Bokmål, Romanian, Russian, Spanish. Will coordinate with Erin to ping about these.

New candidates for supported languages:

- Czech and Slovak are fully translated, with translators asking about getting them included in 1.0.0. Erin is looking for reviewers. I think we have some very interested candidates, and if others confirm their work they'd probably like to be the reviewers for these.

QA update: 
- We found one issue where in old installation if the admin runs tailsconfig without running sdconfig, Ansible was failing. (Thank you john for finding it). Fix is now merged in the release branch
- `Testing automatic requeuing of interrupted deletions`  requeue did not happen, I need someone to verify. (kushal)


# Allie

*Yesterday:*

(Friday)
- Export integration

*Today:*
- Cont'd ^^
- File issues in securedrop-export repo on issues we want to resolve to make export more resilient

*Blockers or Asks:*
None

# Conor

*Yesterday:*
- Non-SD backend tasks, related to staff offboarding

*Today:*
- Review https://github.com/freedomofpress/securedrop-export/pull/6 (hopefully final)
- Non-SD backend tasks

*Blockers or Asks:*
- None

# Erik

*Yesterday:*
(Friday)
- started planning doc for SD Retreat (will discuss w/ team Thursday)
- cont'd collab w/ Nina on Source UI testing
- SD 1.0.0 testing, visual review of Kev's v3 docs PR

*Today:*
- start on pre-release messaging for 1.0.0
- ongoing collab w/ Nina (UX research, prep for retreat, client asks)

*Blockers or Asks:*
None

# Jen

*Yesterday:*

- Friday: PTO
- This morning: review/tested/merged 1.0.0 PR and made backport
- QA - more Tails 4 issues being filed as I go

*Today:*

- 1.0.0-rc2 QA (I'm not super pressed by the one fix merged since rc2 was cut since I'm doing a fresh install)
- Maybe review Kev's v3 docs PR: https://github.com/freedomofpress/securedrop/pull/4763

*Blockers or Asks:*

None

# John

*Yesterday:*

- QA

*Today:*

- QA (NUC7)

*Blockers or Asks:*

- None

# Kev

*Yesterday:*

*Today:*
- Updates to v3 docs PR
- Support work
- Mac Mini QA

*Blockers or Asks:*
None

# Kushal
 
*Today:*
- Original PR I did on Saturday and then backport review today https://github.com/freedomofpress/securedrop/pull/4766
- QA of the hardware + vms
 
*Tomorrow:*
 - QA (NUC5)
 
*Blockers or Asks:*
- `Testing automatic requeuing of interrupted deletions`  requeue did not happen, I need someone to verify #4722

# Mickael

- At mgmt training

# Nina

*Yesterday:*
 
*Today:*
- Updates to UserFeel test!
- Retreat planning
    
*Blockers or Asks:*
- None
 
# Ro

*Yesterday:*
- Test tails 3.16 to resolve Nautilus persistent volume mounting issue
- Test tails 4.0 beta and begin documentation
- Coordinate about upcoming on-site and new training request  
 
*Today:*
- Resolve lint issue on docs pr
- Tails 4.0beta testing continued
- Outreach/support tasks per Support sync this am
    
*Blockers or Asks:*