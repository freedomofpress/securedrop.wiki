Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro
 
# Topics and Call-outs
- SecureDrop Workstation release
  - Mickael will handle RPM release by late PM eastern time

- SecureDrop Client/Proxy release
 - Kushal testing went well, moved the two release PRs into ready
 - If someone approves, Jen can begin the build process later today
 - We'll get packages ready but won't issue release until early next week

- SecureDrop 1.4.0
 - Conor (RM), Allie (Deputy RM)

- Tech Meeting
 - Code style standardization

# Allie
 
*Yesterday:*
- Did another review of Jen's PR for removing duplicate queue jobs
- Updated my Qubes Workstation - one nice-to-have feature would be to add a warning when there's no internet connection just because you might end up wasting 30 minutes for the updater to run to the end before it tells you about a failure with no indicator to check your internet connection
- After rebuilding my Qubes Workstation I was unabled to connect to my staging server so I started rebuilding my staging environment.

*Today:*
- Once staging is back up and running, I can test a fix for the bug Kushal found in my stylesheet PR
- I might take time today to set up Qubes-staging which people tell me is more stable
- Continue to work on potential-crashers issue
*Blockers or Asks:*
None


# Conor
 
*Yesterday:*
- Initial review of F31 docs https://github.com/freedomofpress/securedrop-workstation-docs/pull/45#discussion_r431953653
 
*Today:*
- Re-review of https://github.com/freedomofpress/securedrop-workstation-docs/pull/45 
- Follow-up tasks for support portal migration (e.g. onion)
- Assisting with SDW RPM release as required
 
*Blockers or Asks:*
- None
 
# Erik
 
*Yesterday:*
- Tweaks to Internews fellowship draft
- Merged Kev's docs PR for clarifying SD server requirements of SecureDrop Workstation
- Drafted release bulletins for RPM/client/proxy releases
- Drafted team survey to inform component ownership discussion

*Today:*
- Submit Internews fellowship draft (will add some language re: i18n support)
- Release comms as warranted
- Back to issues review & updates to user stories tracker: https://docs.google.com/spreadsheets/d/1DQEQp-0e6zN-pCPa0qqY-MGtmpc2SN5mzUsR4nEkpCQ/edit#gid=0
 
*Blockers or Asks:*
None rn, sign-off on release comms when ready
 
# Jen
 
*Yesterday:*
- debugged issue on the SF instance, some deets in securedrop-workstation slack channel, will file issue later today
- pushed changes to my duplicate jobs PR
 
*Today:*
- will file issue as described above
- getting client/proxy up and ready for release (im gonna take PTO tomorrow and will be out all next week at my training so want to get the packages up in PRs so that things are convieneint for others to pick up) so that we can merge other stuff
- discussion on #31 - around 2pm eastern?
 
*Blockers or Asks:*
- None
 
# John
 
*Yesterday:*
- #31
 
*Today:*
- The conversation about next steps for #31 that I didn't get to yesterday.

*Blockers or Asks:*

- see above
 
# Kev
 
*Yesterday:*
- Sorted out kernel build VMs, got workstation kernels to build correctly
- Did 0.2.4-0.3.0 workstation RPM update test; worked through copy & paste scenarios, all looks good

*Today:*
- Go through full kernel build process, issue relevant PRs
- Review docs PR for copy & paste
- Release-related tasks
*Blockers or Asks:*
None

# Kushal
 
*Today:*
 * got depresesd while trying to update by clicking the desktop icon
 * Filed https://github.com/freedomofpress/securedrop-workstation/issues/561
 * Reviewed (finally after all the update cry) and commented https://github.com/freedomofpress/securedrop-client/pull/1083#issuecomment-635390040
*Tomorrow:*
* will be back on the patches/pr land 
*Blockers or Asks:*
* none

# Mickael
 
*Yesterday:*
- Release Key update for workstation, still working on tests, almost done:

    - some testing complexity due to (very minor) differences in gpg output in whonix and debian10.

*Today:*
- Workstation 0.3.0 RPM release (https://github.com/freedomofpress/securedrop-workstation/issues/548)

*Blockers or Asks:*
None

# Ro
 
*Yesterday:*
 - Support comms/Wagtail expedition
 - DST comms
 - Fedora 31 upgrade docs (thanks conor for speedy review; have not squashed review commit)
- Qubes workstation setup (in prog)
- Reviewed Nina's rpc dialog issues/writeup in Qubes repo

*Today:*
- brief support comms 
- brief updates on fedora-31 docs pr
- afk to ship David's laptop, did not have time yesterday
- Qubes workstation (cont'd)
*Blockers or Asks:*
- none