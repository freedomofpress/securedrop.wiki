Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina

# Topics and Call-outs

- (Not time-sensitive) Heads up that discussions re: SecureDrop Source Interface footer update + explanatory "risks" page are ongoing, will circulate language in
https://docs.google.com/document/d/1ft71JmAV8ZnNgqIprKvGW8v8BRCwQuj89QiOFTwC1uY/edit (FPF only document right now) for journalist feedback
   - This is MITIG85 in the securedrop threat model

- L10N walkthrough after standup

# Allie

*Yesterday:*
- Submitted a WIP PR #405 for MessageDownloadJob that would be great to get eyes on (Jen? will do! - Jen)
- Reviewed #401 for SendReplyJob

*Today:*
- Review deauth queue PR #404
- Review and manually test Kushal's SDK PR #88 on logout API
- Rewrite MessageSync-specific tests now that "message sync" is in the Controller, get to 100% coverage
- Given time, other things on my radar:
    * use the logout API in the client in anticipation of the SDK PR #88 getting merged
    * move ReplySync to a ReplyDownloadJob

*Blockers or Asks:*
- None

# Conor

*Yesterday:*
- Reviewed and merged SDW USB export flow https://github.com/freedomofpress/securedrop-workstation/pull/259

*Today:*
- Happy to contribute to https://github.com/freedomofpress/securedrop-workstation/pull/263 to get across finish line
- FPF website migration today, will be focused on review of backend changes

*Blockers or Asks:*
- pip-installable wsgi research info should be added to https://github.com/freedomofpress/securedrop/issues/4292 

# Erik

*Yesterday:*

- Cont'd work on SD user survey (including tech requirements) w/ Nina
- Export discussions and follow-up
- 2 phone screens for Newsroom Services Coordinator role
- Work on SD Workstation Fundraising proposal budget

*Today:*

- Tweaks to SD user survey
- Follow-up w/ Qubes team re: fundraising proposal (deferred from yesterday)
- More hiring work re: Newsroom Services Coordinator role
- Review & prioritization of SecureDrop-related backlogs

*Blockers or Asks:*
None

# Jen

*Yesterday:*

- made PR for deauthing queues https://github.com/freedomofpress/securedrop-client/pull/404

*Today:*

- Test a suggested change to https://github.com/freedomofpress/securedrop-client/pull/401 and make if all looks good
- Will look at Allie's PR in client land
- In back to back meetings otherwise, probably won't get to much else

*Blockers or Asks:*

- None

# John

*Yesterday:*

- CI branch filtering
- Digging into Qubes USB handling, fruitlessly

*Today:*

- Alternate mod_wsgi install (https://github.com/freedomofpress/securedrop/issues/4292)

*Blockers or Asks:*

- None

# Kev

*Yesterday:*
Continued with SD Workstation setup woes
Rebased and fixed functional and page layout tests for PR #3274
Support call.

*Today:*
Reviewing PR #4494, working on issue #4266, panel for NSC position.

*Blockers or Asks:*
it's all good!

# Kushal
 
*Today:*
- Created PR for logout call in SDK https://github.com/freedomofpress/securedrop-sdk/pull/88
- Reviewed and merged Saptak's PR
- Then many different Qubes error on my daily box, still trying to fix those.
- l10n review
 
*Tomorrow:*
- reviews

*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
- Export work
- LibreOffice PR

*Today:*
- LibreOffice PR
    
*Blockers or Asks:*
- None

# Nina

*Yesterday:*
 
*Today:*
- UX mtg + notes
- Posted spreadsheet for review re: network activity language (ready for review)
- Initial wireframing on export work
*Blockers or Asks:*
 Review of the above