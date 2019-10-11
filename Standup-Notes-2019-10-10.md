Participants (alphabetical): Allie, Conor, Erik, Jen, John, Kevin, Kushal, Mickael, Nina

# Topics and Call-outs

- Release update
  - Uploaded RC1 packages to test servers, test plan is on the wiki

- Team roles beyond the ones currently defined

    string review/comment point person (the idea here being this is the person who makes sure translation suggestions make their way into PRs - 1 week term, the other approach is to have the LM for the upcoming release do this task, i'm kind of on the fence but do think it would be useful for more people to do this task)

    Action: Leave this responsibility with LM(s) for now

    CI build monitor (makes sure failed nightly/weekly builds get attention - as simple as filing issues for attention - 1 week term): check on https://circleci.com/gh/freedomofpress/workflows/securedrop/tree/develop:

    Action: Erik to be BM until November 10

    - each morning when you come in and determine - did the nightly jobs fail (shown in that list as develop/nightly)? if yes at minimum file a ticket or note on an existing flake ticket (better would be investigating a bit the breakage or figuring out who might know the answer and pinging them) 
    - the same on mondays after the weekly jobs run on sunday

    community review/response person (1 week term, they can pull in whoever needed but are responsible for making sure community people get help/feedback, makes sure dev env setup issues get attention)

    Action: Allie to be CM until November 10


- Valid-Until on FPF servers

- USB detection logic

# Allie

*Yesterday:*
- Reviewed Conor's Whonix PR
- Tested and approved logging PR
- Tested upstream Qube fix which will close export issue #10

*Today:*
- Approved Mickael's version bump PR for securedrop-export
- Review Jen's QThread WIP PR
- Will review https://github.com/freedomofpress/securedrop-debian-packaging/pull/80

*Blockers or Asks:*
None

# Conor

*Yesterday:*
- Mostly non-SD infra work

*Today:*
- ^^, some easy merges

*Blockers or Asks:*
None

# Erik

*Yesterday:*
- Sprint planning and associated follow-up (new issues etc.)
- Support

*Today:*
- Support
- Hiring
- Follow up on docs PR
- Workstation pilot prep

*Blockers or Asks:*
None

# Jen

*Yesterday:*

- release support as needed
- started on the export thread refactor (ticket 561), logic is working so comment if you have thoughts
- made minor docs update to securedrop-deb repo after debugging with peeps in DMs

*Today:*

- any other release support as needed
- updating/adding tests for 561

*Blockers or Asks:*

- none

# John

*Yesterday:*

- Updating Qubes, workstation

*Today:*

- Looking into USB, Admin API

*Blockers or Asks:*

- None

# Kev

*Yesterday:*
- Support
- Prep for on-site
- Review of 1.1.0 test plan

*Today:*
- Cont'd on support/prep

*Blockers or Asks:*

# Kushal
 
Out

# Mickael
 
*Yesterday:*
 
*Today:*
- RC2
- Export UI PR
    
*Blockers or Asks:*
None

# Nina

*Yesterday:*
 
*Today:*
- Notes from UX mtg, provide page for team feedback re: source UI testing
    
*Blockers or Asks:*
None
 