# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 

## 0.4 Release Series Priorities (Q3 and Q4 in 2017)

### SecureDrop 0.4

_Scheduled Release Date: July 25, 2017_

After the 0.4 release that reconciles the `develop` and `master` branches ([#1559](https://github.com/freedomofpress/securedrop/issues/1559)) we will be moving to a more frequent release schedule,
 with planned releases at least every 6 weeks. 

### SecureDrop 0.4.1

_Approximate Release Date: September 5, 2017_

Tickets: https://github.com/freedomofpress/securedrop/milestone/19

#### Logging and Intrusion Detection

* Cleanup OSSEC rules to fix pain points for administrators and improve the SecureDrop monitoring story ([#1712](https://github.com/freedomofpress/securedrop/issues/1712), [#1691](https://github.com/freedomofpress/securedrop/issues/1691), [#1670](https://github.com/freedomofpress/securedrop/issues/1670), [#1667](https://github.com/freedomofpress/securedrop/issues/1667)). 

#### Security Testing

* Roll out financial compensation for the SecureDrop Bugcrowd bug bounty.

#### Deployment / Installation

* Reduce manual steps in the SecureDrop installation process. 

* Review, update, and document Apache configs ([#1775](https://github.com/freedomofpress/securedrop/issues/1775), [#1607](https://github.com/freedomofpress/securedrop/issues/1607))

* Support OCSP Stapling and consider OCSP Must-Staple for HTTPS configs ([#1941](https://github.com/freedomofpress/securedrop/issues/1941))

#### Developer Workflow / CI

* Move to a Docker-based development environment for a faster and smoother developer spin up ([#1748](https://github.com/freedomofpress/securedrop/issues/1748)). 

* Linting and automated style checking in CI ([#1897](https://github.com/freedomofpress/securedrop/issues/1897), [#886](https://github.com/freedomofpress/securedrop/issues/886), [#1634](https://github.com/freedomofpress/securedrop/issues/1634)). 

* Add style guide to contributor guidelines ([#47](https://github.com/freedomofpress/securedrop/issues/47)).

* Improve staging CI builds: workflow for running Circle CI on PRs from forks ([#1826](https://github.com/freedomofpress/securedrop/issues/1826)), stabilize Circle CI builds ([#1825](https://github.com/freedomofpress/securedrop/issues/1825))

#### Testing

* 100% test coverage of SecureDrop application code.

#### Application Code

* First, merge in the Flask-Babel integration for internationalization of the Flask code before the cleanup and refactor below to avoid conflicts. 

* General cleanup of SecureDrop Flask application code: adopt a more standard layout for Flask code, remove circular imports, remove global state, reconsider `config.py`. 

#### Support / Monitoring of SecureDrop Instances

* Automated verification and monitoring of SecureDrop instances.

### SecureDrop 0.4.2

_Approximate Release Date: October 17, 2017_

Tickets: https://github.com/freedomofpress/securedrop/milestone/26

#### Deployment / Installation

* Remove 2FA dependency on console login ([#1283](https://github.com/freedomofpress/securedrop/issues/1283)). 

* Add support for 16.04 Ubuntu ([#1530](https://github.com/freedomofpress/securedrop/issues/1530))

* Switch to upstream for system configuration to reduce custom hardening maintenance burden. 

* System configuration revamp.

#### Application Code

* Remove aging PyCrypto dependency ([#1609](https://github.com/freedomofpress/securedrop/issues/1609)). 

#### Testing

* Enable running the functional tests against an external service for integration testing.

#### UI/UX

* Formal user testing motivates further UI/UX changes and new features.  

### SecureDrop 0.4.3

_Approximate Release Date: November 28, 2017_

Tickets: https://github.com/freedomofpress/securedrop/milestone/27

#### Logging and Intrusion Detection

* Revamp logging: Automatically provide a subset of system alerts to FPF on an optional basis for upstream analysis ([#973](https://github.com/freedomofpress/securedrop/issues/973)).

#### Application Code

* Enable database migrations in journalist interface ([#1419](https://github.com/freedomofpress/securedrop/issues/1419)).

* Conversation view on source and journalist interfaces.

#### CI

* Add grsecurity and AppArmor tests in CI

## 0.5 Release Series Priorities (Q1 2018)

### SecureDrop 0.5

_Approximate Release Date: January 23, 2018_

Tickets: https://github.com/freedomofpress/securedrop/milestone/28

#### Web Application

* Internationalization ([#1851](https://github.com/freedomofpress/securedrop/issues/1851),[#1168](https://github.com/freedomofpress/securedrop/issues/1168)):
  * Internationalize source interface. 
  * Begin accepting translations through a web-based translation platform. 
  * Note: If this is ready to ship (through contributions) before this date, we will merge it into a prior release. 

* Reconsider email notifications from SecureDrop

* Consider configurable auto-delete of submissions ("Disappearing submissions")

* DOS detection/mitigations

#### Developer/CI

* Automation of Tails QA ([#1767](https://github.com/freedomofpress/securedrop/issues/1767))

#### Security Testing

* Streamline security audit process

* Begin security audit process for the next round of major changes (e.g. the journalist API, rewritten application subcomponents) landing

## Next Generation SecureDrop: Prototyping

In order to evolve the SecureDrop architecture, as time permits, we are exploring some prototyping projects. As the prototypes mature, we will bring them into mainline SecureDrop. Prototyping projects include:

### Containerize SecureDrop

SecureDrop deployments currently require two physical servers: the application and monitoring servers, as well as a hardware firewall. While the application and monitoring servers receive automatic updates via apt, the hardware firewall does not. We will explore migrating SecureDrop to a container-based deployment: initially prototyping with Docker and later using CoreOS Container Linux. The goal is to consolidate these three physical components into one physical machine and enable automatic updates across all these containers. 

### SecureDrop Reading Room

Tickets (server): https://github.com/freedomofpress/securedrop/milestone/25

Currently SecureDrop journalist users must use two devices, the Journalist Workstation and the Secure Viewing Station, and transfer documents between them manually via USB. This produces a very clunky and error-prone experience for journalists. The Secure Viewing Station is air-gapped and may not receive timely updates. Managing SecureDrop-specific configuration is difficult due to the amnesiac nature of Tails. 

To address these concerns, this prototyping project is a dedicated Qubes-based SecureDrop workstation for journalists to use to decrypt, read, and work with SecureDrop documents. This workstation would consolidate the Journalist Workstation and Secure Viewing Station into one device, with Xen-based compartmentalization replacing the airgap. 

The automation-related goals are to get the existing SecureDrop architecture running on Qubes (equivalent of the journalist + SVS drives working on one physical machine). We would also need to figure out the provisioning (using SALT management stack to setup VMs) and update story. 

The development goals are to also design and implement a prototype SecureDrop client using a API on the journalist workstation. The earliest this could go to prod is in the SecureDrop 0.5.x release series.  

### SecureDrop Application Code Rewrite

The SecureDrop application code is currently two Python Flask applications that both run on the app server and both write to the same database. We have some cleanup and simplification in the roadmap for the 0.4 release series to break this application up into subcomponents that are as loosely coupled as possible. 

Longer term, we will explore rewriting these subcomponents in Go or Rust. Until we move away from Python, we will consider moving to Django for the journalist interface, which would provide us with migrations support, auth and other useful features out of the box, immediately reducing the amount of Python code that the SecureDrop team needs to maintain.

### Alternatives to OSSEC for SecureDrop Logging

Tickets: https://github.com/freedomofpress/securedrop/milestone/29

SecureDrop currently uses OSSEC for alerts. We should determine if this is still the best tool for the task or if other alternatives, e.g. the Elasticsearch, Logstash, and Kibana (ELK) stack might be a better. The logging solution we choose should also work well in a context where a subset of alerts are sent to FPF for review (on an optional basis, as is planned in the 0.4.x release series). 