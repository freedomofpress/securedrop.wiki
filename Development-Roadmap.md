# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 

## Most recent release

SecureDrop 1.2.2 was released on March 16, 2020. This release contained dependency updates to address a security vulnerability in psutil (CVE-2019-18874) and fix a bug preventing updates to the Admin and Journalist Workstation virtualenv.

See the [release notes](https://securedrop.org/news/securedrop-122-released/) for a summary, and the [changelog](https://github.com/freedomofpress/securedrop/blob/release/1.2.2/changelog.md) for a complete list of changes (including developer-focused and documentation changes).

### SecureDrop 1.3.0

SecureDrop 1.3.0 is scheduled to be released on May 12, 2020. This release will include UI updates to the Source Interface, a new version of OSSEC, a kernel update, and many smaller changes and bugfixes. See our [pre-release announcement](https://securedrop.org/news/securedrop-130-pre-release-announcement/) for details.

## Next Generation SecureDrop: Prototyping

In order to evolve the SecureDrop architecture, as time permits, we are exploring some prototyping projects. As the prototypes mature, we will bring them into mainline SecureDrop. Prototyping projects include:

### SecureDrop Workstation

Workstation repository: https://github.com/freedomofpress/securedrop-workstation

Journalist reading room GUI repository: https://github.com/freedomofpress/securedrop-client

Currently SecureDrop journalist users must use two devices, the Journalist Workstation and the Secure Viewing Station, and transfer documents between them manually via USB. This produces a very clunky and error-prone experience for journalists. The Secure Viewing Station is air-gapped and may not receive timely updates. Managing SecureDrop-specific configuration is difficult due to the amnesiac nature of Tails. 

To address these concerns, this prototyping project is a dedicated Qubes-based SecureDrop workstation for journalists to use to decrypt, read, and work with SecureDrop documents. This workstation would consolidate the Journalist Workstation and Secure Viewing Station into one device, with Xen-based compartmentalization replacing the airgap. 

As of the beginning of 2019, the SecureDrop Workstation is in an alpha state, has [been audited by a third party firm with no major security issues found](https://securedrop.org/news/third-party-audit-integrated-securedrop-workstation-completed/), and we are proceeding with a beta release in early 2020.

### Containerize SecureDrop

SecureDrop deployments currently require two physical servers: the application and monitoring servers, as well as a hardware firewall. While the application and monitoring servers receive automatic updates via apt, the hardware firewall does not. We will explore migrating SecureDrop to a container-based deployment. The long-term goal is to consolidate these three physical components into one physical machine and enable automatic updates across all these containers. 

### Alternatives to OSSEC for SecureDrop Logging

SecureDrop currently uses OSSEC for alerts. We should determine if this is still the best tool for the task or if other alternatives, e.g. the Elasticsearch, Logstash, and Kibana (ELK) stack might be a better. The logging solution we choose should also work well in a context where a subset of alerts are sent to FPF for review.