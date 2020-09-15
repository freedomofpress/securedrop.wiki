# Topics and Call-outs

## dh-virtualenv / setuptools
- One more small tweak (--no-deps) prior to merging
- (Conor) To detect Focal build breakage, should we add a CI check?
- (Kushal) Should be ready
- (Conor) update: upstream discussing focal package uploads again https://github.com/spotify/dh-virtualenv/issues/298#issuecomment-690256646

## Focal staging https://github.com/freedomofpress/securedrop/pull/5486
  - what should be the next step?
  - The GNUPG error seems important block there

## Community PRs
- Type annotation PRs (there are now 4 that appear interdependent), starting with https://github.com/freedomofpress/securedrop/pull/5464
- (kushal), I could not review those as setuptools/packaging fire took time
- will pick up from tomorrow hopefully.

## Template consolidation
- https://github.com/freedomofpress/securedrop-dev-packages-lfs/pull/61 contains the config package with the mimetype library, may be useful for template consolidation work
- Kev to review LFS PR

## Deleted user mgmt
- Relevant to seen/unseen and reply badges
- Add /journalists endpoint in time for 1.6.0 to enumerate users?
- Allie, Erik, Mickael, John, (Jen), Kev

# Allie
 
*Yesterday:*
- Worked on https://github.com/freedomofpress/securedrop-client/issues/1143 because it kept coming up for both seen/unseen and journalist reply badges
- Started developing a fix and test plan for https://github.com/freedomofpress/securedrop-client/issues/1143

*Today:*
- Create a PR with fix for https://github.com/freedomofpress/securedrop-client/issues/1143

*Blockers or Asks:*
- None
 
# Conor
 
*Yesterday:*
- Template consolidation spike with Kev, looking great

 
*Today:*
- Open ticket for securedrop-proxy mimetypes (Mickael has thoughts, ping for input)
- After setuptools PR lands, rebase focal staging env and mark ready for review, "towards" issue. (Kernel must be skipped)
- Investigate reprepro support for same package in multiple channels, for "securedrop-grsec"
 
*Blockers or Asks:*
- Kev: Consolidation spike writeup, will leave you to you, ping if you want input
- Mickael: I'll follow up with the proxy mimetypes issue so you can comment
- 
 
# Erik
 
*Yesterday:*
(Friday)
- Standalone docs repo setup: Switched to LFS, including historical files.
- Backlog grooming: docs, workstation repo

*Today:*
- 2FA docs for Redmine
- Non-SD work

*Blockers or Asks:*
Docs tagging/branching discussion

# John
 
*Yesterday:*
- Packaging work
 
*Today:*

- #5480 (dh-virtualenv, setuptools)
- #856 (virtualenv cleanup)
- #5475 (API work for seen/unseen)

*Blockers or Asks:*

- None

# Kev
 
*Yesterday:*
(Friday)
- Template consolidation spike. We now have a working branch which has three templates: securedrop-workstation-buster, a large template and a small one. Not too much work required to get to that point. Fixed up logging issues while Conor poked at MIME type handling.

*Today:*
- Reviewed fix for RPM handling while setting up dev workstation environment.
- Review packaging PR for MIME types
- Switching over to SD Core issues

*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * Reviewed https://github.com/freedomofpress/securedrop/pull/5484
 * Reviewed https://github.com/freedomofpress/securedrop/pull/5487
   - (pyc files are still there, need more work I think)
* NOTE: having a powerful server helps in reviewing.

*Tomorrow:*

* review train 

*Blockers or Asks:*
* None

# Mickael
 
*Yesterday:*
 - Merged Qt5 support for updater
 - Added build target for F32 securedrop-workstation-config (merged)
 - added config 0.1.4 package to dev lfs 

*Today:*
- Review
- Help w/ focal or template consolidation tasks

*Blockers or Asks:*
None

# Ro

*Today:*
- Responded to a SD decommissioning inquiry
- Some external meeting scheduling for later in the week
- Comms + email excavation
- 1:1s with Kev, Olivia
- SOPS setup in my work vm, Icinga-related pr (today or tomorrow)

*Blockers or Asks:*
- (Ask) Erik 1:1 at your convenience in the next few days
- (Ask) Scheduling note: I'm trying to schedule my extra/ad-hoc meetings on Mondays and Thursdays as much as possible. You'll see some 'low-meeting areas' on my calendar; my preference is for meetings outside those times, but it's not a hard and fast unavailability unless specifically noted.