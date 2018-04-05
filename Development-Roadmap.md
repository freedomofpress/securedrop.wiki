# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 

### SecureDrop 0.6

SecureDrop 0.6 was released on March 13, 2018. Highlights from this release include a major Linux kernel upgrade for the SecureDrop servers and a simplified process for updating workstations and server configurations. [See the release notes for details](https://securedrop.org/news/securedrop-06-released).

### SecureDrop 0.7

This release is slated for May 8, 2018, and relevant issues/pull requests are associated with the [release milestones](https://github.com/freedomofpress/securedrop/milestone/42). In addition to many bugfixes, highlights of this release will likely include:

- a graphical updater for journalist workstations
- support for connecting to the SecureDrop servers using the local network, without using Tor
- daily yes/no email notification to journalists about new SecureDrop submissions

### Later this year

We're anticipating the following major changes to SecureDrop later this calendar year:

- Support for Ubuntu Xenial (16.04)
- An API for the journalist interface, which will be used by the SecureDrop Workstation (see below)
- Support for schema migrations, and for migrating configuration files to newer versions
- UI improvements to the "shared inbox" workflow

### Security Auditing

We anticipate a renewed security audit in late 2018, which will be focused on the SecureDrop Workstation (see below).

## Next Generation SecureDrop: Prototyping

In order to evolve the SecureDrop architecture, as time permits, we are exploring some prototyping projects. As the prototypes mature, we will bring them into mainline SecureDrop. Prototyping projects include:

### Containerize SecureDrop

SecureDrop deployments currently require two physical servers: the application and monitoring servers, as well as a hardware firewall. While the application and monitoring servers receive automatic updates via apt, the hardware firewall does not. We will explore migrating SecureDrop to a container-based deployment: initially prototyping with Docker and later using CoreOS Container Linux. The goal is to consolidate these three physical components into one physical machine and enable automatic updates across all these containers. 

### SecureDrop Workstation

Tickets (server): https://github.com/freedomofpress/securedrop/milestone/25
Tickets (workstation): https://github.com/freedomofpress/securedrop-workstation

Currently SecureDrop journalist users must use two devices, the Journalist Workstation and the Secure Viewing Station, and transfer documents between them manually via USB. This produces a very clunky and error-prone experience for journalists. The Secure Viewing Station is air-gapped and may not receive timely updates. Managing SecureDrop-specific configuration is difficult due to the amnesiac nature of Tails. 

To address these concerns, this prototyping project is a dedicated Qubes-based SecureDrop workstation for journalists to use to decrypt, read, and work with SecureDrop documents. This workstation would consolidate the Journalist Workstation and Secure Viewing Station into one device, with Xen-based compartmentalization replacing the airgap. 

As of April 2018, the SecureDrop Workstation prototype can connect to a SecureDrop server and download submissions. We are in the process of prioritizing, designing and developing additional functionality.

### SecureDrop Application Code Rewrite

The SecureDrop application code is currently two Python Flask applications that both run on the app server and both write to the same database. We should break this application up into subcomponents that are as loosely coupled as possible. Longer term, we will explore rewriting these subcomponents in Go or Rust. 

### Alternatives to OSSEC for SecureDrop Logging

Tickets: https://github.com/freedomofpress/securedrop/milestone/29

SecureDrop currently uses OSSEC for alerts. We should determine if this is still the best tool for the task or if other alternatives, e.g. the Elasticsearch, Logstash, and Kibana (ELK) stack might be a better. The logging solution we choose should also work well in a context where a subset of alerts are sent to FPF for review (on an optional basis, as is planned in the 0.4.x release series). 