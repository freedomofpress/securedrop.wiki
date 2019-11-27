Participants (alphabetical): Allie, Erik, Jen, Kevin, Mickael, Nina, Ro

# Topics and Call-outs

- Release update

 - Deletion issue

   When all submissions are deleted via the JUI, new deletion code tries to delete entire store. Caught by AppArmor but obviously needs to be cleaned up.

 - Kernel-related messaging check-in

 - Potentially RC2 EOD / early tomorrow

QA matrix: https://docs.google.com/spreadsheets/d/1oelFHcB8YGXl6i0pr9P6Q5fOcG8Vsekxcqd_LSw8v8k/edit#gid=0

# Allie

*Yesterday:*
- Print PR; add support for Laserjet printers

*Today:*
- QA on NUC7
- Review segfault PR by EOD https://github.com/freedomofpress/securedrop-client/pull/630 
- Review securedrop-export PR https://github.com/freedomofpress/securedrop-export/pull/31 (or tomorrow)

*Blockers or Asks:*
- Would like to discuss strategy for printer support w/ Mickael

# Erik

*Yesterday:*
- Support & other external comms
- Draft of pre-release messaging: https://docs.google.com/document/d/1XOcOqQ7QGDQAPIi8MtxuIl4usKay8znh_9INS0YqZG4/edit#
- Grant reporting work

*Today:*
- Finish and disseminate pre-release messaging
- Grant reporting work cont'd
- Review & organize workstation backlogs

*Blockers or Asks:*
- None

# Jen

*Yesterday:*
1. mac mini testing
2. PR up with test suite fixes in securedrop-export: https://github.com/freedomofpress/securedrop-export/pull/31
3. started working on securedrop-export removing hardcoded device name

*Today:*
1. finishing fix for deletion, running in CI now so we'll see
2. hopefully finishing removing hard coding of the device name in securedrop-export
3. then adding some architecture thoughts to the relevant issue in securedrop-export

*Blockers or Asks:*

none

# Kev

*Yesterday:*
- Reinstalling SD on 1Us

*Today:*
- Update test plan to include deletion case Jen caught, YubiKey testing
- Reviewed PRs/backports, will continue to do so, aiming to cut RC2 EOD/early tomorrow

*Blockers or Asks:*
None

# Kushal
 
*Today:*

- QA on hardware
- Started poking on multithreaded usage of oqubeslogging 
 
*Tomorrow:*

- finish up the ci PR for client/buster
 
*Blockers or Asks:*
- None

# Mickael
 
*Yesterday:*
 
 - Found root cause of segfault, pr fix is up https://github.com/freedomofpress/securedrop-client/pull/630
 - Work on auto-update template logic for Stretch->Buster update

*Today:*
- review https://github.com/freedomofpress/securedrop-client/pull/631 (print)
- more auto update logic
- Will do vm QA (clean install) once RC2 is up
- Help with release as required

*Blockers or Asks:*
- None
 
# Ro

*Yesterday:*
- Support comms / contract work
- Started installing SD 1.2.0 on hardware
 
*Today:*
- QA cont'd
- DST meeting
    
*Blockers or Asks:*
So far so good, will ask for help if needed :)