### Sprint Planning Meeting, SecureDrop, March 21, 2019
#### Sprint timeframe: Beginning of Day (PDT) 2019-03-21 Beginning of Day (PDT) 2019-04-03

##### 0) Board review

https://github.com/orgs/freedomofpress/projects/1

Release feedback and mini-retro

* Highest degree of delegation we've ever done on a release!
* One of the earlier shipping times—releases often go very late in the day, particularly for anyone not in PT. We're improving.
* Team coordination was smooth, which is grand, because we'll likely do *another* point release in 0.12.2
* Kev already opened an issue for running testinfra against prod, that sounds grand, would complement TBB testing
* considering better ways to manage profusion of HW test scenarios - individual tickets?
* We need that automated Tor browser based tests in CI, otherwise too much time taken in testing the basic steps. (kushal)

##### 1) Special topic: Q2 Goal for the SecureDrop team (April-June)

What is the most important thing we must accomplish by July 1?

Have SecureDrop Workstation and client ready for planned pilot

How do we know that we have accomplished it?
- Clean-up of Qubes templates and provisioning logic, testing with most recent release of Qubes
- Air-gap signed beta1 release that satisfies pilot requirements by end of June
- Research plan for pilot participants completed by end of June

##### 2) Review important dates and time commitments

````
2019-03-22              : Nina OOO
2019-03-25              : Unrelated to sprint: SecureDrop.org goes open source
2019-03-25              : PTO (tentative): Jen
2019-03-26              : PTO (tentative): Mickael
2019-03-29              : Travel day: Jen (IFF) Kushal (IFF)
2019-04-01 to 2019-04-05: Jen and Kushal in Valencia for IFF
````

After sprint period:

````
2019-04-15 to 2019-04-26: Potentially heavy Xenial-related travel, esp. for Kevin
2019-04-30              : Xenial EOL date - instances not upgraded will no longer get security updates of any kind, may need to be removed from directory, reinstalled
````

Note: This is a 9 day sprint due to a Thursday start

Time check: https://docs.google.com/spreadsheets/d/1CdUGLkgQdHwZ3hqbuvz7AUSo5sHC0Vd1awDHXFnnH30/edit#gid=0

##### 3) Agree on must-achieve sprint goals

- Fix critical client regressions and increase test coverage
- Continue applying client visual design
- Break up TBB branch into individual PRs and land in `develop`

##### 4) Task selection and estimation

https://docs.google.com/spreadsheets/d/1FSYwj-u17C6AHq9uejtzsfwgOJ3BofT3hB2IXikamOQ/edit#gid=0

##### 5) Async updates
###### Allie

*Yesterday:*
- Finished fixing/writing tests for https://github.com/freedomofpress/securedrop-client/pull/278, which is now ready for review

*Today:*
- Work on refresh styling https://github.com/freedomofpress/securedrop-client/tree/issue-279-refresh-widget
- Restart hardware install and do qubes install

*Blockers:*
- None
