# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 
## Current project status

### Most recent release

SecureDrop 2.0.0 was released on June 23rd 2021. It removes support for installation on Ubuntu 16.04, removes support for v2 onion services, updates the logic for reply key generation, and includes many other fixes.

SecureDrop 2.0.1 was released on July 8, 2021. This is a maintenance release that updates dependencies and signs the SecureDrop release tag with our [updated signing key](https://securedrop.org/news/why-we-are-rotating-the-securedrop-release-key/). 

SecureDrop 2.0.2 was released on August 12, 2021. It updated the Linux kernel version used by the SecureDrop servers from 5.4.97 to 5.4.136 to include patches for recently discovered security issues.

SecureDrop 2.1.0 was released on October 19th 2021. It included accessibility improvements to the Source Interface, an increased 2FA secret length, and other bugfixes and improvements.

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

- 2021-04-14 - SecureDrop 1.8.1: mainly fixes in support of Ubuntu 20.04 migrations
- 2021-04-30 - Ubuntu 16.04 Xenial is end-of life
- 2021-05-18 - SecureDrop 1.8.2: new keyring shipped to servers; bugfixes
- 2021-06-30 - 2016 SecureDrop Release Key expires (key rotated to 2021 key)
- **SecureDrop Workstation:**
  - **Research/Prototyping:**
    - Workstation i18n
    - User research, design iterations, technical research related to redaction tooling and journalist workflows
    - Research into pyside2 as an alternative to pyqt, as part of improving dependency management story    
  - **Development**
    - Updater stability improvements
    - Follow-up work from audit findings
    - Begin work on Safe Deletion implementation for SecureDrop Client
    - Begin documentation of backup/restore story
- **SecureDrop Server:**
  - **Development:**
    - SecureDrop 2.0.0: Focal/v3-only release; removal of Flag for Reply functionality
    - Ramp up v3 migration & LTS messaging (Twitter, Support Portal)
  - **Research/Prototyping:**
    - Initial prototyping of e2e encryption using Signal Protocol, see https://github.com/freedomofpress/securedrop-e2e/
    - Reproducible builds for securedrop-app-code. Progress towards reproducible wheels for Focal.

### Q3 2021
- **Cross-project:**
  - **Research/Prototyping:**
    - Broaden team understanding of E2E encryption options, esp. Signal Protocol, through continued E2E workgroup
    - Prototype a lightweight SecureDrop Server implementation in Rust (e.g., feature parity with signal-proto branch)
    - Evaluation of 1-3 SecureDrop alternatives (e.g., ease of setup, usability, security) to broaden team knowledge
- **SecureDrop Workstation:**
  - **Research/Prototyping:**
    - Qubes 4.1 compatibility/support
  - **Development:**
    - Finish and ship Safe Deletion and other unreleased fixes
    - "Export all" feature
    - Make SecureDrop Client translatable via Weblate
    - [Tentative] Export to VM / integration of sanitization tools
- **SecureDrop Server:**
  - **Development:**
    - [CI performance and reliability fixes](https://github.com/freedomofpress/securedrop/issues?q=is%3Aissue+is%3Aopen+label%3A%22goals%3A+sick+CI%22)
    - RC build automation
    - Achieve fully reproducible package builds for securedrop-app-code
    - Enable `black` code formatting on SD server repo
    - Improve screen reader support for Journalist Interface and Source Interface

### Q4 2021
- **SecureDrop Server:**
    - Improvements to database integrity and constraints