# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 

## Most recent release
SecureDrop 0.12.0 was released on February 26, 2019. It is the first release to support Ubuntu 16.04 (Xenial) as the base operating system for the *Application* and *Monitor Server*.  As Ubuntu 14.04 reaches end-of-life for security updates on April 30, 2019, all SecureDrop instances installed prior to the release of SecureDrop 0.12.0 will need to be manually upgraded to Ubuntu 16.04. Please see our [detailed instructions](https://securedrop.org/xenial-upgrade).

In addition to support for Ubuntu 16.04, SecureDrop 0.12.0 ships a new kernel version, and includes several smaller changes, including a notice on the *Source Interface* to account for a NoScript/Firefox issue with file uploads. See the [release notes](https://securedrop.org/news/securedrop-0120-released/) for details.

## Upcoming

### SecureDrop 0.12.1

(Releases in the 0.12.x series will be the last releases to be made available for SecureDrop installations running Ubuntu 14.04.)

This is a planned point release to:
- Clean up some smaller issues related to the upgrade flow to Xenial
- Remove JQuery from the SecureDrop web applications (#4211)
- Improve hardware support for NUCs (stretch goal, #4024)
- Update Apache configs for the journalist API (#4023)
- Resolve persistent issues with keyservers during workstation updates (stretch goal, #4128)
- Resolve other high priority bugs as needed

There will be no pre-release announcement for this point release.

**QA and feature freeze begins:** Tuesday, March 12, 2019 (EOD PST)

**Release:** Tuesday, March 19, 2019 (EOD PST)

### SecureDrop 0.13.0

This is a planned regular release that will:
- Python 3 migration for `securedrop-admin` CLI (#3489)
- Consolidate build processes for SecureDrop workstation and SecureDrop core (https://github.com/freedomofpress/securedrop-debian-packaging/issues/34)
- CI and testing improvements: 
   - complete remaining functional testing work (#4029, #3661), 
   - complete SDK/API CI job (https://github.com/freedomofpress/securedrop-sdk/pull/59)

**QA and feature freeze begins:** Tuesday, April 30, 2019 (EOD PST)

**String freeze begins:** Tuesday, May 7, 2019 (EOD PST)

**Release:** Tuesday, May 14, 2019 (EOD PST)

### SecureDrop 0.14.0

This is a planned regular release that will:

- Migrate SecureDrop webapps to Python 3 (#997)
- Support Tor v3 onion services (#2951)
- Parallelize application test suite (#2535)
- API integration testing (#4030)
- Migrate to a static configuration file format (#1966, PR #3850)
- Add automated server state testing against prod SecureDrop servers (#4216)

**QA and feature freeze begins:** Tuesday, June 25, 2019 (EOD PST)

**String freeze begins:** Tuesday, July 2, 2019 (EOD PST)

**Release:** Tuesday, July 9, 2019 (EOD PST)

### SecureDrop 0.15.0 and beyond

- Begin work on Ansible pull to enforce state on running servers (#3136)
- Nightly upgrade in CI (#3018, #1689)

## Next Generation SecureDrop: Prototyping

In order to evolve the SecureDrop architecture, as time permits, we are exploring some prototyping projects. As the prototypes mature, we will bring them into mainline SecureDrop. Prototyping projects include:

### SecureDrop Workstation

Workstation repository: https://github.com/freedomofpress/securedrop-workstation

Journalist reading room GUI repository: https://github.com/freedomofpress/securedrop-client

Currently SecureDrop journalist users must use two devices, the Journalist Workstation and the Secure Viewing Station, and transfer documents between them manually via USB. This produces a very clunky and error-prone experience for journalists. The Secure Viewing Station is air-gapped and may not receive timely updates. Managing SecureDrop-specific configuration is difficult due to the amnesiac nature of Tails. 

To address these concerns, this prototyping project is a dedicated Qubes-based SecureDrop workstation for journalists to use to decrypt, read, and work with SecureDrop documents. This workstation would consolidate the Journalist Workstation and Secure Viewing Station into one device, with Xen-based compartmentalization replacing the airgap. 

As of the beginning of 2019, the SecureDrop Workstation is in an alpha state, has [been audited by a third party firm with no major security issues found](https://securedrop.org/news/third-party-audit-integrated-securedrop-workstation-completed/), and we are proceeding with a beta release in Q2/Q3 of 2019. 

### Containerize SecureDrop

SecureDrop deployments currently require two physical servers: the application and monitoring servers, as well as a hardware firewall. While the application and monitoring servers receive automatic updates via apt, the hardware firewall does not. We will explore migrating SecureDrop to a container-based deployment. The long-term goal is to consolidate these three physical components into one physical machine and enable automatic updates across all these containers. 

### Alternatives to OSSEC for SecureDrop Logging

SecureDrop currently uses OSSEC for alerts. We should determine if this is still the best tool for the task or if other alternatives, e.g. the Elasticsearch, Logstash, and Kibana (ELK) stack might be a better. The logging solution we choose should also work well in a context where a subset of alerts are sent to FPF for review.