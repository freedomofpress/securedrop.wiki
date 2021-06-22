Participants (alphabetical): Allie, Erik, John, Kevin, Kushal, Nina, Ro

# Topics and Call-outs

## 2.0.0

- haveged-related upgrade breakage: Kev discovered issue with upgrade scenario due to unattended-upgrades being very cautious with package removal. It refuses to remove the haveged package as dictated by the control file in securedrop-app-code.

Kushal has a PR in to remove it from the control file, which does mean that haveged is present and running on existing prod systems, even though we don't intend to use it. John is investigating options for removing the package.

Kev has pushed commit to disable haveged in preinst. Worst case scenario, we go with Kushal's fix and still have haveged running. Best case, we fully remove it safely. Second best, we disable it in preinst.

We'll have to do RC4 after that, which Kevin will aim to get done by EOD. May need to push release to Wednesday.
  - +1 from Kushal
  - John will be around on Wednesday
  - Erik can cover on comms as  needed


# Allie
 
*Yesterday:*
- QA https://github.com/freedomofpress/securedrop/issues/5969#issuecomment-864761570

*Today:*
- Finish Senior Security Engineering assignment with Jen
- Test https://github.com/freedomofpress/securedrop-debian-packages-lfs/pull/52
 
*Blockers or Asks:*
- Kev or Kushal: Upgrade scenario worked for me, but am not as familiar with it - perhaps I did something incorrectly? Would appreciate some knowledge sharing to understand inconsistent results.

    - Kev: Yes, noting also that we've seen inconsistent results through QA.


# Conor

(Time off)

# Cory
 
(Off today)
 
# Erik
 
*Yesterday:*
(Thursday)
- Docs PR review
- Hiring & administrative work
 
*Today:*
- Help w/ 2.0.0 as needed
- Hiring & administrative work
 
*Blockers or Asks:*
None
 
# John
 
*Yesterday:*
 
*Today:*
- Catching up
- Erin let me know that Hindi has not been translated, same as last time. We may have to remove support for Hindi. 
 
*Blockers or Asks:*
None
 
# Kev
 
*Yesterday:*
(Friday)
- QA/upgrade troubleshooting

*Today:*
- ^^; review and backport Kushal's fix
- RC4

*Blockers or Asks:*
Allie: Let's touch base on state for SDW for fresh installs

# Kushal
 
*Today:*
 * haveged related breakage and finding one style of solution
 
*Tomorrow:*
 * As required for RC testing.
*Blockers or Asks:*
 * None

# Nina
 
*Yesterday:*
 
*Today:*
 
*Blockers or Asks:*
 
# Ro
 
*Today:*
- Admin ws rebuild docs
- DST planning meeting

*Blockers or Asks:*
- none
    