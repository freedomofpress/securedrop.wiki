Participants (alphabetical): Allie, Conor,  Deeplow, Emmanuel, Erik, Heartsucker, Jen, John, Kevin, Kushal, Mike, Mickael, Nina

# Topics and Call-outs

Release update:
- Need to test cron-apt logic to verify that upgrade through Trusty channel is working as expected
- Please assign yourself to individual tasks in https://github.com/freedomofpress/securedrop/issues/4124

Other issues:
- Large file upload issue & next steps

# Allie

*Yesterday:*
- Finished yubikey setup
- Merged PR that fixes repainting issue
- Security threat modeling and reviewing security docs

*Today:*
- Reviewing https://github.com/freedomofpress/securedrop-client/pull/241, I've run into this issue in the past but can't reproduce following the steps here
- Returning to https://github.com/freedomofpress/securedrop-client/issues/238

*Blockers:*
- None

# Conor

*Yesterday:*
- Reviewing 4116, release channel update

*Today:*
- SecureDrop.org audit

*Blockers:*

# Deeplow

Could use some help with https://github.com/freedomofpress/securedrop-client/issues/144

# Emmanuel (Earthquake proofing my house. Construction noise makes audio difficult, so I'm staying silent. I blame Qubes.)
 
*Yesterday:* 

- Support onboarding
- Suppport issue (omitted details)
- Client questions
 
*Today:*

- Support onboarding as needed
- Support documentation
- Support project board cleanup
    
*Blockers:* None

# Erik

*Yesterday:* 

- Support issue;
- Xenial docs;
- Kick-off for visual identity guidelines work for SecureDrop trademark;
- After discussion w/ Jen, filed https://github.com/freedomofpress/securedrop/issues/4128 to potentially deprecate use of keyservers for release signing key, not time-sensitive but perhaps something to discuss post-0.12.0.
 
*Today:*

- More poking at Xenial docs & staging set-up for some local testing;
- Orientation session with John in a bit;
- Support & non-SD work.

*Blockers:*

None but to keep forward momentum on docs, would be good to have Conor or Mickael's time in the PM for a few clarifications

# Heartsucker

*Today:*
- Pushed up Changelog, release branch

*Tomorrow:*
- Sort out backup/restore problems
    
*Blockers:*
None

# Jen

*Yesterday:*

- Mostly meetings day for me yesterday
- Micah from onionshare pinged me to ask if we'd seen large upload failures, which we are, and on their side they figured out that it's something to do with the Noscript XSS filtering. The root cause is not yet known, the Noscript maintainer is investigating. I tested a couple large file uploads and confirmed we share the same issue. There is a short-term fix we can do in 0.12.0 until this is resolved upstream which I detail in the ticket, needs investigation.
- Worked w heartsucker to push release branch.
- Did not get to import_ok issue so left it in the backlog.

*Today:*

- Pick a unallocated xenial or bugfix out of the pile, I'm not assigned to anything right now

*Blockers:*

- None

# John

*Yesterday:*

- Still onboarding.

*Today:*

- Hopefully finishing onboarding.

*Blockers:*

- None

# Kev

*Yesterday:*

*Today:*

*Blockers:*

# Kushal

*Today:*

- Reviewed and merged #4097 metadata endpoint
- Merged develop with i18n and pushed to the weblate.
- Forum post is done, and also informed the l10n team

*Tomorrow:*

- Add the new language https://forum.securedrop.org/t/please-add-icelandic-to-weblate/1164
- QA as required
- SecureDrop talk in Bangalore

*Blockers:*
    
- None

# Mickael
 
*Yesterday:*

Reviewed heartsucker's PR for do-release-upgrade notification, final testing phase
 
*Today:*

- Will merge ^^ in a few minutes
- Building new packages, will upload to apt-test shortly
    
*Blockers:*

None

# Mike
 
*Yesterday:* securedrop.org code-base docker re-tooling got merged
 
*Today:* Working through remaining websites to upgrade tooling, lots of web related work
    
*Blockers:* None
 
# Nina

*Yesterday:*
 
*Today:*
- Will work on animations for download, briefcase flow
- Will take jab at newness indicators
    
*Blockers:*

