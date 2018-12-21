Participants (alphabetical): Conor, Emmanuel, Erik, Heartsucker, Jen, Kevin, Kushal, Mike, Mickael, Nightwarrior

# Call-outs/discussion

0.10->0.11.0 issue
 -- instructions working 
 -- advisory warranted?
 -> Advisory, Erik will start skeleton, collab w/ Emmanuel and Kev to post

In future release, may need to flip ordering of grsec removal after installation step, to ensure we can push fixes for all SD packages, including broken ones. -> Conor will file

Kushal: Trusty->Xenial question
- tarball from mirror not getting correct checksum
- Conor: not encountered in relation to Xenial, try using VPN

# Conor
 
*Yesterday:* More debugging and reproducing of 0.11.0 upgrade issue, coordination with support. 
 
*Today:* Moderate meeting block, will get in some Xenial ticket time late in the day. AppArmor discussion seems solid, so will take a look at research in https://github.com/freedomofpress/securedrop/issues/3963 and aim to close. 
    
*Blockers:* 
 
# Emmanuel
 
*Yesterday:* Support
 
*Today:* Assisting @zenmonkeykstop and @eloquence with support docs, non-SD work in prep for holiday
    
*Blockers:* None.
 
# Erik
 
*Yesterday:*

- Fun with 0.10.0->0.11.0 issue
- Good discussions with Qubes about UX collab, have debriefed FPF-internally
- Hiring - help with last couple of interviews before the break

*Today:*

- Lots of loose ends across the board before the break, mostly non-SD logistics
- Hiring follow-up

*Blockers:*

- None

# Jen
 
*Yesterday:*

- More hiring fun
- Looked at heartsucker's 212 PR, suggested change to reduce technical debt (and make that change work well with josh's wip PR) a bit in: https://github.com/freedomofpress/securedrop-client/issues/217

*Today:*

- Lighter meeting load today
- Peeking at the functional testing PR
- Second look at https://github.com/freedomofpress/securedrop/pull/3850
- Tomorrow I am starting vacay

    
*Blockers:*

- None

# Kevin

*Yesterday:*

0.10->0.11 issue docs, comms

*Today:*

More support, debugging Qubes issue -- back to sprint tickets, looking into getting logs into securedrop-admin

*Blockers:*

None

# Kushal
 
*Yesterday:*
- Graphical Updater for single instance (where more than 1 NIC is present) 
- `from PyQt5.QtCore import *` is segfaulting on my system
- Testing the static config PR
- Bad day otherwise, spent a lot of time staring on the screen.
 
*Today:*
- Updating review, looking into iptables rules update so _apt user can call out on Xenial ( https://github.com/freedomofpress/securedrop/pull/3978 )

*Blockers:*
None
 
# Mike
 
*Yesterday:* No SD work.
 
*Today:* Responding to PR review on GCE task. Not planning other SD work.
    
*Blockers:* None.
 
# Mickael
 
*Yesterday:*

- Finished compiling and configuring kernel that disables wireless. Tested locally in VMs, everything is passing, tried on my NUC, everything working fine. 
 
*Today:*

- Uploading new kernel to apt-test
- Coordinate on Xenial tasks

*Blockers:*
None

# Nightwarrior

*Yesterday:* No SD work

*Today:* freedomofpress/securedrop-client#105

*Blockers:* None
