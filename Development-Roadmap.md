# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 
## Current project status

### Most recent release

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

### Q4 2021
- **Cross-project**
  - Onboard 2-3 new team members
  - Onboard Outreachy intern
- **SecureDrop Workstation:**
  - **Development:**
    - Ship Safe Deletion changes
    - Investigate pyqt -> pyside2 migration
- **SecureDrop Server:**
    - Release SecureDrop 2.2.0
    - Conclude accessibility improvements for JI/SI
    - Support 11th-gen Intel chipsets for servers (kernel)

### Q1 2022
- **Cross-project**
  - Onboard 1-2 new team members
- **SecureDrop Workstation:**
  - **Development:**
    - Seen/unseen
    - Make SecureDrop Client translatable via Weblate
- **SecureDrop Server:**
    - Release SecureDrop 2.2.0
    - Conclude accessibility improvements for JI/SI
    - Support 11th-gen Intel chipsets for servers (kernel)
