# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 
## Current project status

### Most recent release

SecureDrop 1.6.0 was released on October 7, 2020. This release included a Tor update, various bugfixes, improved error-handling, and a number of community contributions.


### SecureDrop Workstation Pilot

A pilot project is underway to evaluate the use of Qubes OS as the foundation of an integrated SecureDrop Workstation, with a graphical SecureDrop Client application. See our [blog post](https://securedrop.org/news/piloting-securedrop-workstation-qubes-os/) for more information.

## Roadmap

### Legend

**SecureDrop Core:** the SecureDrop server code, and any other code required to operate a traditional SecureDrop installation. See the [securedrop](https://github.com/freedomofpress/securedrop) repository for more information.  SecureDrop Core releases are coupled to the [Tails release calendar](https://tails.boum.org/contribute/calendar/) where possible.

**SecureDrop Workstation:** an integrated workstation environment that can connect to a SecureDrop server. See the [securedrop-workstation](https://github.com/freedomofpress/securedrop-workstation) repository for more information.

**⋯ = ongoing**\
**✔ = completed**\
**✘ = not completed**

[[Roadmap/Archive]]

### Q3 2020 - July to September

- **SecureDrop Workstation:**
  - **Releases/Key Dates**
    - Opportunistic component releases
    - **(~August)** Pilot ends
  - **Development:**
    - P1: Template consolidation
    - P2: Read/unread support
    - P3: Reply badges (attribution of journalist authors to each other)
    - ✔ Support multiple resolutions in the SecureDrop Client
  - **Developer-Focused Changes:**
    - ⋯ Add developer documentation around debugging and building Qt
    - Build automation for workstation subprojects (reduce developer time consumed with preparing releases)
    - Integration testing for workstation components
  - **Support/outreach:**
    - v2 Onion service deprecation announcement
    - Decommission pilot users or support long-term production usage
  - **Research/prototyping:**
    - ⋯ Design/research options for read/unread in the SecureDrop Client
    - Reproducible build spike to support improvements to build automation
    - Tipline integration (Signal) support
    - Exploration on redaction and sanitization workflows
- **SecureDrop Core:**
  - **Releases/Key Dates:**
    - **(July 28)** SecureDrop 1.5.0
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
    - SecureDrop Workstation Audit 2
  - **Development:**
    - P1: Finalize template consolidation
    - P2: Highlight sources with unseen submissions in the SecureDrop Client (pending SecureDrop 1.6.0)
    - P3: Complete work on reply badges
  - **Support:**
    - Onboard new pilot orgs
- **SecureDrop Core:**
  - **Releases/Key Dates**:
    - **(October 7)** SecureDrop 1.6.0
  - **Development:**
    - Dual support for Ubuntu 16.04 and Ubuntu 20.04
  - **Support:**
    - Ramp up v3 migration & LTS messaging (Twitter, Support Portal)
  - **Research/Prototyping**
    - Investigate reproducible builds for core packages
    - Begin research into paths off python-gnupg (consider AGE, x25519), opportunistic end-to-end encryption

### Q1 2021

- **SecureDrop Workstation:**
  - **Research/Prototyping:**
    - Additional research & prototyping re: export to VMs; begin researching user needs around redaction
    - UX design exploration around consolidated update experience
    - Investigate static code analysis tools
  - **Development:**
    - P1: [Depending on implementation] Synchronize users via `/users` endpoint to resolve attribution issues when relying on replies
    - P2: Improvements to deletion UI in SecureDrop Client
    - P3: Build automation for SecureDrop Workstation release artifacts
    - P4: Iterative towards flexible grid system for the Client to allow for smaller window sizes and screen resolutions
- **SecureDrop Core:**
  - **Development:**
    - Migration plan/docs for Focal upgrade (may require code changes)
    - Improvements to source account deletion UX in Journalist Interface
    - 2021-01-26: SecureDrop 1.7.0: Org name support; improved v2/v3 warnings; switch to PNGs for Journalist Interface; expanded langauge support; misc. developer-focused changes
    - 2021-02-23: SecureDrop 1.8.0: Focal support (and associated docs/migration tooling); built-in end-of-life for Xenial support; require v3 for fresh installs on Focal; expanded hardware support via new kernel

### Q2 2021

- 2021-04-30 - Ubuntu 16.04 Xenial is end-of life
- **SecureDrop Workstation:**
  - **Research/Prototyping:**
    - Workstation i18n
    - Qubes 4.1 compatibility/support
  - **Development**
    - Updater stability improvements
    - Export to VM
    - Filter by codename feature
- **SecureDrop Core:**
  - **Development:**
    - SecureDrop 2.0.0: Focal/v3-only release
    - Ramp up v3 migration & LTS messaging (Twitter, Support Portal)
  - **Research/Prototyping:**
    - Decide on future use of python-gnupg in SecureDrop / potential mid-term replacement