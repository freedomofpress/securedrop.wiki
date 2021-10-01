Participants (alphabetical): Allie (async), Conor, Erik, Kushal

# Topics and Call-outs

## SD 2.0.2 prep
- Conor to prepare backport of kernel-related changes, which should unblock RC1 deb creation
- Kushal to build RC1 debs

## Future meeting with PySide/Qt upstream
- Looking into training/review options for near future


# Allie
 
*Yesterday:*
(Friday)
- Opened some PRs around developer virtual environment setup for workstation components with updates to packages and docs
- Reviewed https://github.com/freedomofpress/securedrop-dev-packages-lfs/pull/118
- Tuned into our FPF Twitch stream and watched Ken Thompson interview (https://www.youtube.com/watch?v=EY6q5dv_B-o)

*Today:*
- Export issue to skip unlocking an already unlocked device (this has been on my list for a while and i'd like to get it into the upcoming client release)
- Release the SDK
- Prep for client and export releases
- If there's time look into print driver bug that makes you have to attempt print more than once in order to work

*Blockers or Asks:*
- https://github.com/freedomofpress/securedrop-proxy/issues/90 up for discussion
- https://github.com/freedomofpress/securedrop-proxy/pull/91 ready for review

# Conor

*Yesterday:*
- Reuploaded workstation kernel packages, Kev reviewed and merged
 
*Today:*
- Merged server kernel PR into develop (not yet backported to release branch)
- Backport server kernel PR into release branch
- Testing workstation kernels in dev env
- Review in VMs of TLS1.3 changes https://github.com/freedomofpress/securedrop/pull/5988
 
*Blockers or Asks:*
- None
 
 
# Erik
 
*Yesterday:*
(Friday)
- Time off
 
*Today:*
- SecureDrop/SecureDrop Workstation support
- Newsroom Support Coordinator follow-up
- Fundraising comms edits/review as needed

*Blockers or Asks:*
None
 
 
# Kushal
 
*Today:*
 - Many iterations https://github.com/freedomofpress/securedrop/pull/5988
*Tomorrow:*
- Review Conor's changes, build RC1 debs
 
*Blockers or Asks:*
Lmk if there's anything I need to know for git-lfs PR
 
 
    