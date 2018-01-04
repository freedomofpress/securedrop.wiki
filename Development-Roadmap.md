# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 

## SecureDrop 0.5.x Release Series (Q4 2017 - Q1 2018)

### SecureDrop 0.5.1

String and feature freeze: January 9, 2018
Release date: January 16, 2018

* Ship new Tor releases via `securedrop-config` deb package ([#2106](https://github.com/freedomofpress/securedrop/issues/2106)).

### SecureDrop 0.5.2

Release date: End of January (Tentative)

* SecureDrop kernel update release: this is high priority and requires significant QA/testing energy prior to sending to production. 

* SecureDrop threat model refresh: Currently under internal review, planned for public release end of January.

## SecureDrop 0.6.x Release Series (Q1, Q2 2018)

### SecureDrop 0.6

Approximate release date: March 13, 2018

* Add support for 16.04 Ubuntu ([#1530](https://github.com/freedomofpress/securedrop/issues/1530))

* Add grsecurity testing in CI

## Security Auditing

* Streamline security audit process - slated for Summer 2018

* Begin security audit process for the next round of major changes (e.g. the journalist API, Qubes workstation) landing - slated for Summer 2018

## Next Generation SecureDrop: Prototyping

In order to evolve the SecureDrop architecture, as time permits, we are exploring some prototyping projects. As the prototypes mature, we will bring them into mainline SecureDrop. Prototyping projects include:

### Containerize SecureDrop

SecureDrop deployments currently require two physical servers: the application and monitoring servers, as well as a hardware firewall. While the application and monitoring servers receive automatic updates via apt, the hardware firewall does not. We will explore migrating SecureDrop to a container-based deployment: initially prototyping with Docker and later using CoreOS Container Linux. The goal is to consolidate these three physical components into one physical machine and enable automatic updates across all these containers. 

### SecureDrop Reading Room

Tickets (server): https://github.com/freedomofpress/securedrop/milestone/25
Tickets (workstation): https://github.com/freedomofpress/securedrop-workstation

Currently SecureDrop journalist users must use two devices, the Journalist Workstation and the Secure Viewing Station, and transfer documents between them manually via USB. This produces a very clunky and error-prone experience for journalists. The Secure Viewing Station is air-gapped and may not receive timely updates. Managing SecureDrop-specific configuration is difficult due to the amnesiac nature of Tails. 

To address these concerns, this prototyping project is a dedicated Qubes-based SecureDrop workstation for journalists to use to decrypt, read, and work with SecureDrop documents. This workstation would consolidate the Journalist Workstation and Secure Viewing Station into one device, with Xen-based compartmentalization replacing the airgap. 

The automation-related goals are to get the existing SecureDrop architecture running on Qubes (equivalent of the journalist + SVS drives working on one physical machine). We would also need to figure out the provisioning (using SALT management stack to setup VMs) and update story. 

The development goals are to also design and implement a prototype SecureDrop client using a API on the journalist workstation. The earliest this could go to prod is in the SecureDrop 0.5.x release series.  

### SecureDrop Application Code Rewrite

The SecureDrop application code is currently two Python Flask applications that both run on the app server and both write to the same database. We should break this application up into subcomponents that are as loosely coupled as possible. Longer term, we will explore rewriting these subcomponents in Go or Rust. 

### Alternatives to OSSEC for SecureDrop Logging

Tickets: https://github.com/freedomofpress/securedrop/milestone/29

SecureDrop currently uses OSSEC for alerts. We should determine if this is still the best tool for the task or if other alternatives, e.g. the Elasticsearch, Logstash, and Kibana (ELK) stack might be a better. The logging solution we choose should also work well in a context where a subset of alerts are sent to FPF for review (on an optional basis, as is planned in the 0.4.x release series). 