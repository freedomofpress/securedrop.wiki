# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 
## Current project status

### Most recent release

A bugfix release, SecureDrop 1.4.1, was released on June 25, 2020.This release included a fix for the `securedrop-admin` utility, to correctly validate the instance configuration when v3 onion services are disabled. See the [release notes](https://securedrop.org/news/securedrop-1_4_1-released/) for details.

SecureDrop 1.4.0 was released on June 17, 2020. This release included: version update to Tor 0.4.3.5; improved validation of server configuration changes and detection of misconfigurations; update to the SecureDrop release signing key expiration date; and several additions to documentation. See the [release notes](https://securedrop.org/news/securedrop-1_4_0-released/) for details.

### SecureDrop Workstation Pilot

A pilot project is underway to evaluate the use of Qubes OS as the foundation of an integrated SecureDrop Workstation, with a graphical SecureDrop Client application. See our [blog post](https://securedrop.org/news/piloting-securedrop-workstation-qubes-os/) for more information.

## Roadmap

### Legend

**SecureDrop Core:** the SecureDrop server code, and any other code required to operate a traditional SecureDrop installation. See the [securedrop](https://github.com/freedomofpress/securedrop) repository for more information.  SecureDrop Core releases are coupled to the [Tails release calendar](https://tails.boum.org/contribute/calendar/) where possible.

**SecureDrop Workstation:** an integrated workstation environment that can connect to a SecureDrop server. See the [securedrop-workstation](https://github.com/freedomofpress/securedrop-workstation) repository for more information.

**⋯ = ongoing**\
**✔ = completed**\
**✘ = not completed**


### Q2 2020 - April to June

- **SecureDrop Workstation:**
  - **Releases/Key Dates:**
    - **⋯** Opportunistic component releases
    - **✔** **(April 2020)** Pilot begins
    - **✔** **(before June 30)** SecureDrop keyring update
    - **✔** **(before May 26)** fedora-31 update
  - **Development:**
    - **✔** Support for RPC policy changes for copy/paste & logs export
    - **✔** Misc. stability and performance improvements
    - **⋯** Make preflight updater single-stage, improve UX
    - **⋯** SecureDrop Client stability improvements around source deletion
    - **⋯** Support multiple resolutions in the SecureDrop Client 
  - **Developer-Focused Changes:**
    - SecureDrop Client Functional testing improvements
    - **✔** Add SecureDrop Client Integration testing to test styling throughout the client UI
    - **✔** SecureDrop Client CSS refactoring
    - **⋯** Add developer documentation around debugging and building Qt
  - **Support/outreach:**
    - **⋯** Support pilot participants
  - **Research/prototyping:**
    - **✔** Design/research options for “Export to VM” workflow in the SecureDrop Client
    - **⋯** Design/research options for read/unread in the SecureDrop Client
    - **⋯** Research interviews with pilot participants
- **SecureDrop Core:**
  - **Releases/Key Dates:**
    - **✔** **(May 13)** SecureDrop 1.3.0
    - **✔** **(June 17)** SecureDrop 1.4.0
    - **✔** **(before June 30)** SecureDrop keyring update
  - **Development:**
  - - **✔** Small improvements to Source UI
    - **✔** Security/maintenance focus
  - **Support/outreach:**
    - **✔** Promote HTTPSE Rulesets for opt-in pilot
  - **Research/prototyping**
    - **✔** Collaboration with Tor Project on Onion Names via HTTPSEverywhere
    - First exploratory spikes for Ubuntu 18.04/20.04 upgrade

### Q3 2020 - July to September

- **SecureDrop Workstation:**
  - **Releases/Key Dates**
    - Opportunistic component releases
    - **(~August)** Pilot ends
  - **Development:**
    - P1: Template consolidation
    - P2: Read/unread support
    - P3: Export to VMs
    - Smaller opportunistic improvements
  - **Developer-Focused Changes:**
    - Build automation for workstation subprojects (reduce developer time consumed with preparing releases)
    - Integration testing for workstation components
  - **Support/outreach:**
    - v2 Onion service deprecation announcement
    - Decommission pilot users or support long-term production usage
  - **Research/prototyping:**
    - Reproducible build spike to support improvements to build automation
    - Tipline integration (Signal) support
    - Exploration on redaction and sanitization workflows
- **SecureDrop Core:**
  - **Releases/Key Dates:**
    - **(July 28)** SecureDrop1.5.0: 
    - **(August 25)** SecureDrop 1.6.0
    - **(September 22)** SecureDrop 1.7.0
  - **Development:**
    - Deprecation warning for v2 onion services
  - **Support/outreach:**
    - Migration to v3 onion services (with HTTPS Everywhere?)
  - **Research/prototyping:**
    - Deeper investigation of first findings from Ubuntu 18.04/20.04 spikes
    - Decision on HTTPSEverywhere pilot, SecureDrop.org integration
    - Journalist API v2 improvements
    - Source Interface user research: codename UX

### Q4 2020 - October to December

- **SecureDrop Workstation:**
  - **Research/Prototyping:**
    - Workstation i18n
- **SecureDrop Core:**: 
  - **Releases/Key Dates**:
    - **(November 3)** SecureDrop 1.8.0
    - **(December 15)** SecureDrop 1.9.0 
  - **Research/Prototyping**
    - Investigate the path off python-gnupg (consider AGE, x25519), opportunistic end-to-end
    - Investigate reproducible builds for core packages

### Q1 2021

- Tentative: Release SecureDrop 2.0.0 (Ubuntu 18/20.04 + v3 onion services only)

### Q2 2021

- 2021-04-30 - Ubuntu 16.04 Xenial is end-of life