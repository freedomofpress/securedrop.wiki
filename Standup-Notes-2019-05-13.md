Participants (alphabetical): Allie, Conor, Erik, Heartsucker, Jen, John, Kevin, Mike, Mickael, Nina (async)

# Topics and Call-outs
- Reminder: Feature & string freeze for 0.13.0 on Wednesday (EOD)

# Allie

*Yesterday:*
(until Friday) @ PyCon. 
- Client release

    - Now able to test the client on Qubes (this is HUGE)

- "First name / last name" support in SecureDrop core requiring an alembic migration

    - Sets us up for the client first-name greeting from the login screen

    - Makes it so admins can create new accounts with first and last name

    - Makes it so admins and journalists can edit first and last name from both the admin and accounts interfaces


*Today:*
- Review Nina's work on Empty State: https://github.com/freedomofpress/securedrop-ux/issues/54
- Review heartsucker's PR on moving timeout logic from client to SDK: https://github.com/freedomofpress/securedrop-client/pull/362/files
- Lightly review heartsucker's QueueAPI branch: https://github.com/freedomofpress/securedrop-client/tree/api-queue
- Finish first and last name PR

*Blockers:*
None

# Conor

*Yesterday:*
-Mostly non-SD backend tasks

*Today:*
- Looking into lint fix PR that Jen opened
- Standing by for requested changes on two (2) SDW RPM-related PRs

*Blockers:*
- Mike: building new CI image will "automatically" enable it in CI, yes? Yes - assuming there's been no changes to that logic in the repo.

# Corbin / Clint
- Doing a couple of commits today on unhandled exceptions that were identified in audit

# Erik

*Yesterday:* 
(Friday)
- Work on SD fundraising proposal
- Review open UX issues
- Cont'd work on hiring for Newsroom Services Coordinator role

*Today:*
- Review Kev's hardware recommendations PR
- Prep for sprint planning meeting on Wednesday

*Blockers:*
None

# Heartsucker

- Moving timeout logic to SDK, PRs ready in SDK and client, needs new release

# Jen

*Yesterday:*

- Merged rmol's TBB branch, be on the lookout for test flakes and please file issues so we can kill them quickly
- Linting not working locally was apparently a major confusion for peeps at pycon, made a PR but will get staging CI passing on that today

*Today:*

- Investigating this https://github.com/pypa/pipenv/pull/3304/files to see if it solves our pipenv woes regarding not being able to update a single dependency, else we are going to ditch pipenv. If anyone has gotten further on this research lmk and I'll stop
- Last week we found an issue with gpg key import not working in Qubes in the client (which means we can't send replies), going to continue working on that today
- Review SDK timeout PR - would appreciate others reviewing this also (i see allie marked that in her review pile thanks!!)

*Blockers:*

- None

# John

*Yesterday:*

- PyCon

*Today:*
- Review https://github.com/freedomofpress/securedrop-workstation/pull/251
- Review https://github.com/freedomofpress/securedrop-workstation/pull/174
- Other reviews

*Blockers:*

- None

# Kev

*Yesterday:*
- Work on docs PR to rebuild workstation from scratch - might include code changes to get config

*Today:*
- Cont'd work on ^^
- Regular support tasks

*Blockers:*
None

# Kushal

Sick day

# Mickael
 
*Yesterday:*
- Updated Trusty cleanup PR based on Jen's feedback, ready for another review
- Wrote up a comment on export strategy

*Today:*
- Review, more on ^^

*Blockers:*
None

# Mike
 
*Yesterday:* Moving the securedrop-ci culler job to circleci
 
*Today:* Still porting job over - that's 90% done so I expect it'll be finished by EOD, ops contractor on-boarding
    
*Blockers:* None
 
# Nina (async)

*Yesterday:*
- Friday was "off" but did some tweeks to documentation per discovered bugs
 
*Today:*
- Taking the AM off to make-up for hours on Friday & to garden
- in @ 2pm
- Flag For Reply stuff for workstation (will maaaybe have something prep'd for tomorrow)
- Network Activity Indicator stuff for workstation; goal to review tomorrow in pre-Sprint Planning UX review
    
*Blockers:*
- Do new leaves & blossoms blocking my satelite dish count?
 