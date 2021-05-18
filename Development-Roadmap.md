# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 
## Current project status

### Most recent release

SecureDrop 1.8.0 was released on March 11th 2021. This release includes support for Ubuntu 20.04 (Focal Fossa), and several other improvements. It was followed by two bugfix releases: 
- SecureDrop 1.8.1 on April 14, 2021 to provide a smoother migration experience to Ubuntu 20.04.
- SecureDrop 1.8.2 on May 18, 2021 to fix an issue with OSSEC email deliverability, improve large restores, and provide a new signing key for future releases.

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

### Q1 2021

- **SecureDrop Workstation:**
  - **Research/Prototyping:**
    - Additional research & prototyping re: export methods (USB or networked), export to VMs; begin researching user needs around redaction
    - UX design exploration around consolidated update experience
    - Investigate static code analysis tools
  - **Development:**
    - P1: Reliably synchronize user database in anticipation of features that require attribution (e.g., seen at message level)
    - P2: Improvements to deletion UI in SecureDrop Client
    - P4: Iterative towards flexible grid system for the Client to allow for smaller window sizes and screen resolutions
- **SecureDrop Core:**
  - **Development:**
    - P1: Focal support and migration plan/docs for Focal upgrade (may require code changes)
    - P2: Improvements to source account deletion UX in Journalist Interface
    - **2021-01-26:** SecureDrop 1.7.0: Org name support; improved v2/v3 warnings; switch to PNGs for Journalist Interface; expanded language support; misc. developer-focused changes
    - **2021-03-11:** SecureDrop 1.8.0: Focal support (and associated docs/migration tooling); built-in end-of-life for Xenial support; require v3 for fresh installs; expanded hardware support via new kernel

### Q2 2021

- 2021-04-13 - Potential SecureDrop 1.8.0 release date
- 2021-04-30 - Ubuntu 16.04 Xenial is end-of life
- **SecureDrop Workstation:**
  - **Research/Prototyping:**
    - Workstation i18n
    - User research (redaction tooling, journalist workflows, other)
  - **Development**
    - Updater stability improvements
    - Export to VM
    - Continued improvements to database integrity
    - Build automation for SecureDrop Workstation release artifacts
- **SecureDrop Core:**
  - **Development:**
    - SecureDrop 2.0.0: Focal/v3-only release
    - Ramp up v3 migration & LTS messaging (Twitter, Support Portal)
  - **Research/Prototyping:**
    - Decide on future approach to file/message encryption (including python-gnupg in securedrop / potential mid-term replacement)
    - Reproducible builds for securedrop-app-code
    - Investigate full-disk encryption options

### Q3 2021
- **SecureDrop Workstation:**
  - **Research/Prototyping:**
    - Filter by codename feature
    - Qubes 4.1 compatibility/support