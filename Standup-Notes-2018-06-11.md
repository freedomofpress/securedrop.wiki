Participants (alphabetical): Conor, Emmanuel, Erik, Harris, Loic, Mike, Mickael

# Conor

*Yesterday:* Worked closely with Josh on the workstation. SD staging inside Qubes so that SD engineers could use Qubes to do mainline SD development. Went very well. Long story short, have a pretty well packaged staging env that requires some manual setup. 

*Today:* Prioritizing Xenial upgrade testing work. Switching from mon to app workflows.
    
*Blockers:* None

# Emmanuel

*Yesterday:* NSE Hiring, CoC comms catchup, SD Support

*Today:* SD Support, CoC catchup and discussion, 0.8.0 research
    
*Blockers:* None.

# Erik

Reminders: sprint planning Wednesday, architecture meeting Thursday

*Yesterday:* Unrelated PR and docs work

*Today:* Prep for sprint on Wednesday, non-SD work
    
*Blockers:* None

# Harris

*Yesterday:*

*Today:* Start working on directory related features.

*Blockers:* None

# Loic

Fixed a bug report related to a string (Swedish translation). Good response from the translator community for 0.8.0. Hopeful that we can get Swedish ready for 0.8.0.

# Mike

*Yesterday:* Removing 2FA from logins

*Today:* Working on xenial testing
    
*Blockers:* None

# Mickael

*Yesterday:* Removing 2FA from logins [w/ Mike].

*Today:* Kernel follow-up
    
*Blockers:* None

# Extended discussion

- Mickael: High level flow for merging kernel strings. If we merge the PR for the kernel update -- will CI fail? 
- Conor: We just started managing this inside the SD repo. Staging VMs would break because they'd be pinning a dependency they'd be calling out to the apt server.
- Would merge right after code freeze. Will have to update staging VMs to use apt-test.
