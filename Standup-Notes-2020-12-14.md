Participants (alphabetical): Erik, John, Kevin, Kushal
 
# Topics and Call-outs

## v2/v3 transition

-> Meeting deferred to tomorrow when Mickael can join

- Should banner language change for 1.7.0 release?
- Other technical changes or messaging related to v3/Focal transition?

> Update Required: Your SecureDrop servers are still running v2 onion services, which are being phased out for security reasons. In February 2021, v2 onion services will be disabled, and your SecureDrop servers may become unreachable. Learn More -> https://docs.securedrop.org/en/stable/v3_services.html
 
## How to get a prod vm for the debian packages on Focal for testing?

- (Kushal) Right now we only have staging Focal VMs. How can we start having a Focal prod VM, so we can test the whole Tails workflow, e.g., restore backup?
  - (Kev) Can we update Vagrantfiles to get a Focal version in? In terms of what migrations to test in Focal, are we planning to have v2 remaining by then?
  - (Kushal) No, but even so we still have to test the code.
  - (Kev) Maybe spin up the virtualized apt server using upgrade scenario, then update the app/mon server configurations to pull from that, using extra /etc/hosts entry. Will poke today.

# Allie
 
PTO
 
# Conor

PTO
 
# Erik
 
*Yesterday:*
(Friday)
- Worked w/ Allie to get SDK PR over the finish line
- i18n themed backlog grooming
- Audit call & follow-up
 
*Today:*
- [deferred] v2/v3 transition discussion for 1.7.0
- Prep for round 2 of Git workshop tomorrow
- Support for Board mtg on budget as needed
 
*Blockers or Asks:*
None; reminder: on PTO from 12/17 (Thursday)

# John
 
*Yesterday:*

- wordlists, learning time, backlog grooming
 
*Today:*

- working on client issue
- merge passphrase PR
- review org name PR
 
*Blockers or Asks:*

- none
 
# Kev
 
*Yesterday:*
(Friday)
PTO
 
*Today:*
- Reviewing Mickael's sshd config Pr
- Support for Focal prod VM install (see above)
 
*Blockers or Asks:*
None
 
# Kushal
 
 Friday: started writing https://github.com/freedomofpress/securedrop/wiki/Usage-of-Molecule-and-Ansible-for-development
 
*Today:*
* Updated https://github.com/freedomofpress/securedrop-client/pull/1089 with review comments
* Started researching about https://github.com/freedomofpress/securedrop/issues/1261
  - will update the issue with steps tomorrow morning.
  
*Tomorrow:*
 * Next tasks, #1261 comment
*Blockers or Asks:*
 * We have to figure out how to deal wtih prod vms to test. (see discussion above)

# Mickael

PTO
