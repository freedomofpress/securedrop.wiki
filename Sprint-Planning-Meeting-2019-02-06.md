### Sprint Planning Meeting, SecureDrop, February 6, 2019
#### Sprint timeframe: Beginning of Day (PST) 2019-02-06 to Beginning of Day (PST) 2019-02-20

##### 0) Board review

https://github.com/orgs/freedomofpress/projects/1

Still tendency to heavily underestimate infrastructure-related changes (e.g. Trusty/Xenial build channels) -- anything that involves infra/dev collab, work across repos, lots of testing. Let's more systematically break those down.

##### 1) Review important dates and time commitments

```
2019-02-06 to 2019-02-08: PTO: Mickael
2019-02-11              : New hire joins the team
2019-02-11 to 2019-02-15: SecureDrop On-Site: Kev (with Harlo from training team)
2019-02-12              : QA begins for SecureDrop 0.12.0 (feature freeze)
2019-02-18              : Toronto + US Holiday: President's Day
2019-02-19              : String freeze / pre-release announcement for SecureDrop 0.12.0 (EOD PST)
```

Time check: https://docs.google.com/spreadsheets/d/1cUwtld6oVRKh0vS4o7Uk0GMnhuZSHXsrh3O_VWO_3fs/edit#gid=0

##### 2) Agree on must-achieve sprint goals

- Resolve all must-have pre-requisites for Ubuntu Xenial support in SecureDrop 0.12.0
- Successfully on-board new team member to SecureDrop core development
- Minimally, implement stopgap restrictions for large file uploads

##### 3) Task selection and estimation

https://docs.google.com/spreadsheets/d/1MnF2id0yQJFbXrYmnuz_5L_GoKbp4MjlbNm2YBI21oI/edit#gid=0

##### 4) Mini stand-up


######  Erik

*Yesterday:* 
- Client user stories walkthrough with Allie
- Messaging for landing page scanner deploy \o/
- Prep for sprint today 
- Assorted non-SD work
 
*Today:*
- Follow-up from sprint planning in a bit & other issues/specs work
- Non-SD work
    
*Blockers:*

###### Jen

*Yesterday:*

- Usual meetings in the AM
- Wrote up dependency processes, please review and comment: https://docs.google.com/document/d/1DRih6Z_o1GVSvukluiYYei61Hgvsb5AbBn2M9nAKLMw/edit
- Made changes to my journalist reply gpg PR, before merging I do want to test the scenario mickael found... which requires a trusty->xenial upgrade, so I am gonna run through that this afternoon

*Today:*

- Do my xenial upgrade test before my journalist reply PR is merged 
- Code walkthrough client w/Allie if schedules align in the PM
- Review / merge https://github.com/freedomofpress/securedrop-client/pull/241, there's a SQLAlchemy mystery in there with regard to check constraints that would be good to understand

*Blockers:*

- None

###### Kushal

*Today:*

- Reviewed updating dependency draft.
- Reviewd https://github.com/freedomofpress/securedrop/pull/4099 
- Reviewed and approved https://github.com/freedomofpress/securedrop-sdk/pull/63 still need one small update though.
- Commented on https://github.com/freedomofpress/securedrop-sdk/issues/64, I am in favor of splitting objects as heartsucker suggested.

*Blockers:*
    
- None