Participants (alphabetical): Conor, Emmanuel, Erik, Heartsucker, Jen, Kevin, Kushal, Mike, Mickael, Nightwarrior

# Call-outs

- Erik: I recommend that we do the support sync today, just to check in on news org comms needed for the Xenial transition

# Conor

*Yesterday:* Reviewed wireless driver removal from kernel *in VMs*. Deployed Nagios config changes by Jen trying to reduce alert noise to admins during nightly reboot window. Discussed pam auth settings on issue, so we can PR and close that ticket. 

*Today:* Pam auth PR is up already! Will review that. Otherwise focusing on review to close out sprint. Looks like iptables rules needs a rebase to remove conflict.

*Blockers:* Pinging Kushal for review of the firewall PR

# Emmanuel
 
*Yesterday:* SD Support! Client prospecting
 
*Today:* Client call under support! Reaching out to clients re any support issues
    
*Blockers:* None

# Erik

*Yesterday:* 

Hiring, light support work, prep for sprint planning, non-SD work

*Today:*

- Hiring (phone screens, candidate calls & folow-up)
- Prep for sprint planning
- UX catch-up with Nina
    
*Blockers:*

None

# Jen

*Yesterday:*

- Low meeting load due to 1:1s + hiring stuff
- Looked at Nagios config, made a change to hopefully reduce alert noise for admins
- Final review/merged heartsucker's server pgp key bugfix
- Looked at nightwarrior's client UI fix here: https://github.com/freedomofpress/securedrop-client/pull/218, suggested another path forward using QSizePolicy
- Reviewed https://github.com/freedomofpress/securedrop-client/pull/216, dropped a comment that was potentially causing no download/decrypt

*Today:*

- Investigate Tor Browser 8 / Selenium compliance, which I didn't get to yesterday
- Look at https://github.com/freedomofpress/securedrop-client/pull/214

*Blockers:*

- None

# Kev

*Yesterday:*

- Went through wireless removal PR on Mac Minis, looks good

*Today:*

- More support-related work + client
- Testing of 7 series NUCs, trying to get it working with grsec kernel + updated version of network driver. If that works, will work w/ Mickael to get into formal build.

*Blockers:*

None

# Kushal
 
*Yesterday:*

- Vagrant install rabbithole
- Finally managed to test #4015 (AppArmor profile for Xenial )
- Started re-review #3850 (static config)
 
*Today:*

- iptables PR review
- static config review
 
*Blockers:*

None

# Mickael
 
*Yesterday:*

Reviewed Conor's firewall PR
Opened PR for modification of common ath
 
*Today:*

Merged kernel PR
Planning to work on Apache config changes
    
*Blockers:*

None

# Mike
 
*Yesterday:* Renewed certificate for tor-apt repo.
 
*Today:* None
    
*Blockers:* None

# Nightwarrior

*Yesterday:* 

Was going through #92

*Today:*

Looking into UI bugfix 

*Blockers:* None
 