Participants (alphabetical): Allie, Conor, Erik, John, Kevin, Kushal, Mickael


# Top 3 priorities during 3/24-4/7 sprint

1) Finalize and land key deliverables for SecureDrop 1.8.1 release
2) Restore reproducibility for SecureDrop Workstation build artifacts; update docs
3) Finalize design for SecureDrop Client Safe Deletion and begin implementation
 
# Topics and Call-outs

## Reproducible wheels PR
https://github.com/freedomofpress/securedrop-debian-packaging/pull/238
- Mickael to do first pass review today
- Knowledge share in the near future

## Code of Conduct across repos
- Proposal: Single community team for all FPF open source repos, make a call to the larger FPF org for participation

- https://otter.technology/code-of-conduct-training/

# Allie
 
*Yesterday:*
- Reviewed translations PR from John
- Started debugging https://github.com/freedomofpress/securedrop-export/issues/66
- Code of Conduct discussion with Erik
- Lurk at safe-deletion kickoff

*Today:*
- Finish running through John's PR Test Plan
- Continue https://github.com/freedomofpress/securedrop-export/issues/66
- Review Kushal's bootstrapping PR

*Blockers or Asks:*
-  None

# Conor
 
*Yesterday:*
- Signal review, no progress on upgrade boxes
 
*Today:*
- Creating upgrade scenario for Focal. Will need to port packaging logic, then test in-place upgrades. If no objections, I will move hosting of boxes S3 -> git-lfs (in new repo)
- Initial review of wheels PR
 
*Blockers or Asks:*
- None
 
# Erik
 
*Yesterday:*
- Set up phone screen for Internews fellowship
- Started investigating updater / update-xfce-settings issue, no repro yet
https://github.com/freedomofpress/securedrop-workstation/issues/668#issuecomment-810770939
 
*Today:*
- Write up Redmine server migration test plan
- Join Safe Deletion Client kick-off chat
- More technical work on updater issue as time allows

*Blockers or Asks:*
 None
 
# John
 
*Yesterday:*

- Out
 
*Today:*

- Catching up on PRs reviewed or stuck 
- Client safe deletion meeting
 
*Blockers or Asks:*

- None

# Kev
 
*Yesterday:*
- PR for securedrop requirements updates
 
*Today:*
- testinfra PR re-review
- SSH config PR / backup logo PR
- CI issue on Kushal's PR
 
*Blockers or Asks:*
None
 
# Kushal
 
*Today:*
 * https://github.com/freedomofpress/securedrop-debian-packaging/pull/238
*Tomorrow:*
 * More on the above
*Blockers or Asks:*
 * None

# Mickael
 
*Yesterday:*
- Updated/merged python3-setuptools fix, disabled dom0 CI task
- started review of https://github.com/freedomofpress/securedrop-debian-packaging/pull/238
- rebuilding mon server
- started reviewing threat model assessment
*Today:*
- more of the above, focusing on threat model assessment to get back to auditors today (if needed)
-  safe deletion meeting
- PTO tomorrow

*Blockers or Asks:*
- none 
