Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina, Ro

# Topics and call-outs

Reminder: Let's finish up vote on standup time by the end of this sprint. https://www.demochoice.org/dcballot.php?poll=sdstandup

Export discussion
- John's prototype proposal: attach all printers / all USB stroage devices to export VM

Kernel issue for SD core kernels -- two of the same NUC models by John/Kevin showing different behavior (one does not boot at all)

# Allie

*Yesterday:*
(Friday)
- Allie/Kushal sync re: client code
- Allie/Nina sync re: export UX

*Today:*
- rebase and move to "ready for review": https://github.com/freedomofpress/securedrop-export/pull/16
- Responding to review comments re: proxy logging
- Review persist replies PR
- Review tiny docs change PR
- Work w/ deeplow on his PR
- Working on print flow

*Blockers or Asks:*
None

# Conor

[Skipping standup]

# Erik

*Yesterday:*
(Friday)
- Hiring (phone screen)
- Non-SD work & travel

*Today:*
- Sprint prep
- Support & workstation pilot follow-up

*Blockers or Asks:*
None

# Jen

*Yesterday:*
Took impromptu PTO

*Today:*

This morning I:

Did a bunch of testing in Qubes of the server down/timeout issues, discovered that when the server is down we get a weird "JSON parsing error" in the client, which we need to handle: https://github.com/freedomofpress/securedrop-proxy/issues/13

https://github.com/freedomofpress/securedrop-client/pull/578 back to ready for review

This afternoon I:

I will do a round of review/commenting after this

I also owe testing on kushal's qrexec logging service and thoughts on what we want to be logging in our sd-log VM, which I will start on today

*Blockers or Asks:*

- None

# John

*Yesterday:*

- Out and away

*Today:*

- Export device auto attachment

*Blockers or Asks:*

- None

# Kev

*Yesterday:*

*Today:*
- Support tasks
- Kernel debugging
- Attempting to reproduce reply GPG key not being created
- Ran into issues w/ upgrade scenario

*Blockers or Asks:*
None

# Kushal
 
*Today:*
- PR for change in the code to have multiple wheels for python 3.7 https://github.com/freedomofpress/securedrop-debian-packaging/pull/85
- PR for the wheels for Python3.7 in buster https://github.com/freedomofpress/securedrop-debian-packaging/pull/86
- Started reviewing https://github.com/freedomofpress/securedrop/pull/4855
 
*Tomorrow:*
- PTO

*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
(Friday)
- More work on buster templates for SDW -- if you `make template` on `master`, you should be able to get buster grsec templates side-by-side w/ stretch
- Reviewed logging PR for proxy

*Today:*
- Debugging kernel issue
- Following up on proxy logging PR
- Take a pass through wbaid PR: https://github.com/freedomofpress/securedrop/pull/4879
    
*Blockers or Asks:*
None, happy to help w/ Qubes USB attachment issues as needed

# Nina

*Yesterday:*

*Today:*
- Focusing on print/export based on review of UX issues w/ Allie

*Blockers or Asks:*
 
# Ro
Time off

# Deeplow

*Today:*
- worked a bit on: https://github.com/freedomofpress/securedrop-client/pull/597

*Blockers or Asks:*
- (low priority, Allie) having issues in: https://github.com/freedomofpress/securedrop-client/pull/597/files/69f12b589d256f3ed93322e72f8d6c102dae7598..d4aca82e2ced3463af726d041b5abd65c01ff955#diff-ccbb0db36351f2226aa9a8d20e943187