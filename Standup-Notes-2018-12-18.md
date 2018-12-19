Participants (alphabetical): Conor, Emmanuel, Erik, Heartsucker, Kevin, Kushal, Mike, Mickael, Nina

# Call-outs

0.10.0->0.11.0 upgrade issues 

securedrop-ossec-agent postinst throws sed "unterminated string" error. Possible root cause is that OSSEC upgrade did not complete successfully.
postinst replaces hostname with IP address to work around issue that has since been fixed.

Questions:
- Are impacted instances successfully getting OSSEC alerts?
- Why did sed change fail on impacted instances?

Support meeting later today (more details in Semaphor/Confluence soon), in particular ^^

# Conor
 
*Yesterday:* Investigated Xenial AppArmor rules (https://github.com/freedomofpress/securedrop/issues/3962); unable to get a working journalist reply. Not convinced it's AppArmor causing the problems, so proposing a separate issue. Still a few more tweaks warranted on AppArmor to close that issue, though.
 
*Today:* Analyzing support comms and triaging potential point release to resolve unupgraded instances.
    
*Blockers:* Ongoing kernel changes (remove wireless); let's not upload to apt-test yet, to reserve for 0.11.1~rc1.
 
# Emmanuel
 
*Yesterday:* Support, non-SD work
 
*Today:* Support, keeping track of 0.10.0->0.11.0 upgrade issues and can help with messaging
    
*Blockers:* None
 
# Erik
 
*Yesterday:*

- Support-related outreach & follow-up
- Churning through most landing page outreach related to Referrer Policy, subdomains
- Start on a Xenial, workstation beta timeline draft
 
*Today:*

- More on Xenial/beta timline
- Back to some final pre-holiday hiring work
- Work on UX funding proposal w/ Nina
- Draft download behavior spec for client
    
*Blockers:*

None

# Heartsucker

Working on static config -- split of config turning out larger than expected.

Would be nice to get eyes on: https://github.com/freedomofpress/securedrop-client/pull/212

# Jen

PTO

# Kevin

*Yesterday:*

- support re: upgrade issue

*Today:*

- support re: upgrade issue

*Blockers:*
 
None

# Kushal
 
*Yesterday:*
 - Morning support work/testing an idea for the same support ticket.
 - https://github.com/freedomofpress/securedrop/issues/3968 trying to figure out cause of error
 - Trying to identify user inputs required for the xenial upgrade

*Today:*
 
*Blockers:*

- None
 
# Mike
 
*Yesterday:* Had a little time drilling on GCE kill functionality. Spent a lot of time trying to do it in python API, and then i folded back to use gcloud tooling... and now i'm kinda blocked.
 
*Today:* Maybe a little time on that ^ Maybe...
    
*Blockers:* None
 
# Mickael
 
*Yesterday:*

- Pushed new config to disable wireless on grsec kernel, will hold off on uploading packages, local testing seems sound
 
*Today:*

- Will work on 0.10.0->0.11.0 upgrade issue
    
*Blockers:*

# Nina

*Yesterday:*

Visual design & grant work 

*Today:*

Grant work
    
*Blockers:*

None